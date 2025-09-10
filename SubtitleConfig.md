# Understanding the Configuration File

The `FSTB-CreateSubtitles` workflow is controlled by a central configuration file: `--FSTB-SubtitleGenerator.config`. This file acts as the "brain" of the entire process, defining every step from audio extraction to final subtitle output. It is a highly flexible and powerful JSON-based file with a few special features designed for readability and project-specific customization.

This guide covers the core concepts of the configuration file: its special format, how project-specific overrides work, and the high-level structure of the `SharedObjects` and `Workers` sections.

### The Hybrid-JSON Format

The configuration file is primarily a standard JSON file, but with enhancements to improve readability and maintainability. Before the tool parses the configuration, it performs a pre-processing step with two key features:

1.  **Comments:** You can add comments to your configuration file to explain different sections or temporarily disable lines. Any line starting with `//` will be stripped out and ignored by the parser.

    ```json
    {
      // This is a comment and will be removed.
      "SourceLanguage": "Japanese"
    }
    ```

2.  **Multi-line Strings:** This feature allows you to write long text blocks, like AI prompts, in a natural way without cluttering them with `\n` escape characters. Text enclosed in special markers (`=___...` and `___=`) is automatically converted into a valid single-line JSON string.

<details>
<summary><b>Example: How a Multi-Line Prompt is Processed</b></summary>
<br>
<b>What you write in the <code>.config</code> file:</b>
<pre lang="json"><code>
{
  "$id": "MySystemPrompt",
  "$type": "AIPrompt",
  "Text": "
=_______________________________________

# System Prompt

This is the first line of my prompt.
This is the second line.

_______________________________________="
}
</code></pre>
<b>What the tool sees after pre-processing:</b>
<pre lang="json"><code>
{
  "$id": "MySystemPrompt",
  "$type": "AIPrompt",
  "Text": "\r\n# System Prompt\r\n\r\nThis is the first line of my prompt.\r\nThis is the second line.\r\n"
}
</code></pre>
</details>

### Configuration Merging: Base and Override Files

To allow for project-specific tweaks without modifying the main configuration, the tool uses a two-file system:

1.  **Base Configuration:** ` --FSTB-SubtitleGenerator.config`
    *   This is your main configuration file containing the complete workflow definition.
2.  **Override Configuration:** `my-video.wipconfig`
    *   For each video project (e.g., `my-video.mp4`), you can create an optional `.wipconfig` file with the same base name.
    *   This file is used to **override** or **add** settings for that specific project only.

When the tool runs for `my-video.mp4`, it first loads the base config and then merges the contents of `my-video.wipconfig` on top of it. The merge logic is as follows:
*   **Simple Properties:** For top-level properties like `SourceLanguage`, the value in the `.wipconfig` file completely replaces the value from the base config.
*   **The `Workers` Array:** This is handled intelligently. Instead of replacing the entire array, the tool finds workers in the base config that match workers in your override file (based on `$type` and key IDs like `TranscriptionId` or `TranslationId`). It then merges the properties, allowing you to change a single parameter (like `Enabled: false`) without redefining the entire worker. You can also add new workers using the special `$insertAt` property.

<details>
<summary><b>Example: Using <code>.wipconfig</code> to disable a worker</b></summary>
<br>
<b>If your base config has a <code>visual-analyst</code> worker:</b>
<pre lang="json"><code>
// In --FSTB-SubtitleGenerator.config
"Workers": [
    // ... other workers
    {
      "$type": "TranscriberImageAI",
      "Enabled": true,
      "TranscriptionId": "visual-analyst",
      // ... many other properties
    }
]
</code></pre>
<b>And you want to disable it for just one project, your <code>my-video.wipconfig</code> would be:</b>
<pre lang="json"><code>
// In my-video.wipconfig
{
  "Workers": [
    {
      "$type": "TranscriberImageAI",
      "TranscriptionId": "visual-analyst",
      "Enabled": false
    }
  ]
}
</code></pre>
You don't need to copy all the other properties. The tool will find the matching worker and just change `Enabled` to `false`.
</details>

### The `SharedObjects` Section

This section allows you to define an object once and then reuse it multiple times throughout the `Workers` array. This is extremely useful for reducing duplication and making the configuration easier to manage.

The mechanism uses two special properties:
*   `$id`: Used within the `SharedObjects` array to give a unique name to a reusable object.
*   `$ref`: Used within the `Workers` array to reference an object defined in `SharedObjects`.

<details>
<summary><b>Example: Defining and Reusing a Transcriber Tool</b></summary>
<br>
<b>First, define the tool in <code>SharedObjects</code>:</b>
<pre lang="json"><code>
"SharedObjects": [
    {
      "$id": "TranscriberToolPurfviewWhisper",
      "$type": "TranscriberToolAudioPurfviewWhisper",
      "ApplicationFullPath": "C:\\Path\\To\\Whisper\\faster-whisper-xxl.exe",
      "Model": "Large-V2"
    }
],
</code></pre>
<b>Then, reference it in multiple workers:</b>
<pre lang="json"><code>
"Workers": [
    {
      "$type": "TranscriberAudioFull",
      "TranscriptionId": "full-whisper",
      "TranscriberTool": { "$ref": "TranscriberToolPurfviewWhisper" }
    },
    {
      "$type": "TranscriberAudioMergedVAD",
      "TranscriptionId": "mergedvad",
      "TranscriberTool": { "$ref": "TranscriberToolPurfviewWhisper" }
    }
]
</code></pre>
Now, if you need to change the Whisper model or path, you only have to do it in one place.
</details>

### The `Workers` Array: The Core of the Pipeline

The `Workers` array is the most important part of the configuration. It is a list that defines the step-by-step pipeline for processing your video.

*   **Sequential Execution:** The workers are executed **strictly in the order they are listed** in the array. This is fundamental. A worker that needs data from another worker must be placed *after* it in the list.

*   **Producer/Consumer Model:** The entire system is built on a principle where workers **produce** data (collections of timed items with metadata) and other workers **consume** that data by referencing it.

    For example, here is a simplified data flow:
    1.  An `AudioExtractorFromVideo` worker **produces** an audio track and gives it the `AudioExtractionId: "audio"`.
    2.  A `TranscriberAudioFull` worker **consumes** the audio track by referencing `SourceAudioId: "audio"`. It then **produces** a transcription object with `TranscriptionId: "full-whisper"`. The items inside this object contain the actual transcribed words in a metadata field named `VoiceText`.
    3.  A `TranscriberImageAI` worker (configured as `onscreentext`) is set to **consume** timed items that have a `GrabOnScreenText` metadata field (which you add manually). It then **produces** a new transcription object (`TranscriptionId: "onscreentext"`) where its items have the OCR result stored in an `OnScreenText` metadata field.
    4.  Finally, a `TranslatorGoogleV1API` worker **consumes** the `full-whisper` transcription. It is configured to look inside the items for metadata fields like `VoiceText` (or `OnScreenText`), translate their values, and then **produce** a new translation object where its items have the result stored in a `TranslatedText` metadata field.

This chain of dependencies, linking producers and consumers via unique IDs and specific metadata keys, is what forms the workflow.

The workers fall into four main categories, each with its own detailed configuration page:
*   **[Audio Extractors](SubtitleConfigWorkersAudioExtractors)**: Extract and process audio from the video.
*   **[Transcribers](SubtitleConfigWorkersTranscribers)**: Generate text and metadata from audio, video, or files.
*   **[Translators](SubtitleConfigWorkersTranslators)**: Translate text generated by transcribers.
*   **[Outputs](SubtitleConfigWorkersOutputs)**: Generate the final `.srt` files and other reports.