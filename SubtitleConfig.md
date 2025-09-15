# Configuration File Overview

The `FSTB-CreateSubtitles` workflow is controlled by a central configuration file: `--FSTB-SubtitleGenerator.config`. This file acts as the "brain" of the entire process, defining every step from audio extraction to final subtitle output. It is a highly flexible and powerful JSON-based file with a few special features designed for maintainability and project-specific customization.

This guide covers the core concepts of the configuration file: its special format, how project-specific overrides work, and the high-level structure of the `SharedObjects` and `Workers` sections.

### The Hybrid-JSON Format

The configuration file is primarily a standard JSON file, but with enhancements to improve maintainability. Before the tool parses the configuration, it performs a pre-processing step with two key features:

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

### Hierarchical Configuration Overrides

The subtitle engine features a powerful hierarchical configuration system that allows for project-specific and folder-specific settings. It is designed to make managing different settings for various projects (e.g., different languages, different AI models) seamless and organized.

The core principle is that the tool starts with a base configuration and then progressively overrides it by scanning the directory path from the configuration's location down to the folder containing your video file.

#### The Key Override Files

In any directory, you can place one of two specially named files:

1.  **The "Root" Config File:** (`--FSTB-SubtitleGenerator.config`)
    *   **Function:** When the tool encounters a file with this name in a subdirectory, it **completely discards** the configuration it had and **starts fresh** with this one as the new base for this folder and all folders inside it.
    *   **Use Case:** Ideal for a large project or a category of videos that requires a fundamentally different workflow (e.g., using different AI engines or prompts entirely).

2.  **The "Override" Config File:** (`--FSTB-SubtitleGenerator.override.config`)
    *   **Function:** This file is used to **tweak** the currently active configuration. Its settings are merged on top of the existing settings, changing only the parameters you specify.
    *   **Use Case:** Perfect for making small adjustments for a specific folder, like disabling one worker, changing a language, or adjusting a batch size.

#### The Rules of Precedence (From Lowest to Highest)

The final configuration for any given video file is determined by applying settings in the following specific order. Each step overwrites any values set by the previous steps.

1.  **Base Config:** The tool loads the main `--FSTB-SubtitleGenerator.config` file you provide in the command line.
2.  **Path Traversal (Top to Bottom):** The tool scans each directory from the base config's folder down to the video's folder. In *each* directory, it applies the following:
    a. **Folder Name Language Shortcut:** If the directory name contains a language code (e.g., `[ja]`, `[en]`), it sets the `SourceLanguage`.
    b. **New Root Config:** If a `--FSTB-SubtitleGenerator.config` file is found, the current configuration is **replaced** entirely.
    c. **Override Config:** If a `--FSTB-SubtitleGenerator.override.config` file is found, its settings are **merged** on top.
3.  **File Name Language Shortcut:** Finally, if the video filename itself contains a language code (e.g., `my-video [ja].mp4`), that `SourceLanguage` will override any other language setting.

<details>
<summary><b>Example: A Practical Folder Structure</b></summary>
<br>
Imagine your files are organized like this:
<pre>
C:\Tools\FSTB-CreateSubtitles\
├── --FSTB-SubtitleGenerator.config  (Base config, SourceLanguage: "ja")
└── Videos\
    ├── Noches de Pasión [es]\ (Folder shortcut sets SourceLanguage to spanish)
    │   └── Noches de Pasión.mp4
    ├── IPVR-233
    │   └── IPVR-233-A.mp4
    │   └── IPVR-233-B.mp4
    ├── SIVR-136
    │   ├── --FSTB-SubtitleGenerator.override.config (Disables the visual-analyst)
    │   └── SIVR-136.mp4
    └── Special Project\
        ├── --FSTB-SubtitleGenerator.config (A completely new Root config)
        └── videoD [fr].mp4               (Filename shortcut sets SourceLanguage to "fr")
</pre>

Here is how the configuration would be resolved for each video:

*   **For `Noches de Pasión.mp4`:**
    1.  **Load Base:** The tool starts by loading the main config from `C:\Tools\FSTB-CreateSubtitles\`. The active `SourceLanguage` is `"ja"`.
    2.  **Scan Path:** It descends into the `Noches de Pasión [es]` folder.
    3.  **Apply Folder Override:** It detects the `[es]` language shortcut in the folder name. This has higher precedence than the base config.
    4.  **Result:** The final configuration is the base config, but with `SourceLanguage` overridden to `"es"`.

*   **For `IPVR-233-A.mp4` and `B.mp4`:**
    1.  **Load Base:** The tool starts with the main config. The active `SourceLanguage` is `"ja"`.
    2.  **Scan Path:** It descends into the `IPVR-233` folder. It finds no language shortcuts or override/root config files inside.
    3.  **Result:** No overrides are applied. The final configuration is simply the unmodified base config from the root folder. `SourceLanguage` remains `"ja"`.

*   **For `SIVR-136.mp4`:**
    1.  **Load Base:** The tool starts with the main config (`SourceLanguage: "ja"`).
    2.  **Scan Path:** It descends into the `SIVR-136` folder.
    3.  **Apply Override File:** It finds `--FSTB-SubtitleGenerator.override.config` and merges its contents. If this file contains a setting to disable the `visual-analyst` worker, that setting now overwrites the corresponding value from the base config.
    4.  **Result:** The final configuration is the base config, but with the specific modifications from the override file applied (e.g., `visual-analyst` is now disabled). The `SourceLanguage` is still `"ja"`.

*   **For `videoD [fr].mp4`:**
    1.  **Load Base:** The tool starts with the main config from the root.
    2.  **Scan Path:** It descends into the `Special Project` folder.
    3.  **Apply New Root:** It finds a new `--FSTB-SubtitleGenerator.config` file. The tool **discards the original configuration completely** and loads this new file as its base for this directory and any subdirectories.
    4.  **Apply Filename Override:** It then processes the filename `videoD [fr].mp4`. The `[fr]` language shortcut has the highest precedence of all.
    5.  **Result:** The final configuration is the one defined in `Special Project`, but with its `SourceLanguage` now forcefully set to `"fr"`.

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