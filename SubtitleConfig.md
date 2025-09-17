# Configuration File Overview

This configuration file acts as the "brain" of the entire process, defining every step from audio extraction to final subtitle output.

The engine uses a **hierarchical configuration system** designed to make managing different settings for various projects seamless and organized. The core philosophy is that the main configuration file acts as a **master template** where all possible steps ("workers") are defined but most are disabled. You then use **override files** in specific subdirectories to enable and fine-tune the exact set of workers needed for a particular workflow.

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

The tool builds its final configuration for any given video by starting with the base template and progressively applying settings from override files found along the video's directory path.

#### The Key Files

1.  **The Base "Template" Config:** (`--FSTB-SubtitleGenerator.config`)
    *   **Location:** In your main `FSTB-CreateSubtitles` directory.
    *   **Function:** This file defines **all possible workers** and shared objects for the entire system. In the new workflow philosophy, nearly all workers in this file are set to `"Enabled": false`. It serves as a complete library of available processing steps.

2.  **The subfolder "Override" Config File:** (`--FSTB-SubtitleGenerator.override.config`)
    *   **Location:** Inside a workflow subdirectory (e.g., `Staging/` or `ManualHQWorkflow/`).
    *   **Function:** This file is used to **tweak** the base configuration. It typically contains a list of workers with `"Enabled": true` to activate a specific pipeline. It can also change parameters or point `TranscriberClone` workers to different sources. This is the primary mechanism you will use.

3.  **The subfolder "Replace" Config File:** (`--FSTB-SubtitleGenerator.config`)
    *   **Location:** Inside a workflow subdirectory (e.g., `CustomWorkflow/`).
    *   **Function:** If you place a file with the same name as the original in a subdirectory, it **completely replaces** the base template for that folder and any folders inside it.
    *   **Use Cases:**
        *   **Creating a fundamentally different workflow:** Ideal for a large project that needs its own unique set of workers, AI models, or prompts without affecting your default setup.
        *   **Safely testing changes to the master config:** You can copy the main `--FSTB-SubtitleGenerator.config` into a test project's subfolder, experiment with new settings in that isolated "sandbox," and once you are satisfied with the results, copy your modified version back to the root directory to apply the changes globally. This allows you to develop and validate a new configuration without breaking your primary workflow.

#### The Rules of Precedence (From Lowest to Highest)

The final configuration for any video is determined by applying settings in this specific order:

1.  **Base Config:** The tool loads the main `--FSTB-SubtitleGenerator.config` template from the root directory.
2.  **Path Traversal (Top to Bottom):** The tool scans each directory from the base config's folder down to the video's folder. In *each* directory, it applies:
    a. **Folder Name Source Language Shortcut:** A folder name with a valid language in brackets sets the source language (ex., `[es]` => same as having an override file with SourceLanguage = "es").
    b. **New Root Config:** If a new root config is found, the current configuration is **replaced**.
    c. **Override Config:** If an `override.config` file is found, its settings are **merged** on top of the current configuration. This is how the workflow is activated.
3.  **File Name Language Shortcut:** A language code in the video filename itself (e.g., `my-video [es].mp4`) has the final say.

<details>
<summary><b>Example: The Staging -> HQ Workflow Folder Structure</b></summary>
<br>
This is how the system is designed to be used.

<pre>
C:\FSTB-CreateSubtitles\
├── --FSTB-SubtitleGenerator.config      (The BASE template with all workers defined but DISABLED)
│
├── Staging\
│   ├── --FSTB-SubtitleGenerator.override.config  (This file ENABLES the simple Whisper + Google Translate workflow)
│   └── MyNewScene_Video\
│       └── MyNewScene.mp4
│
└── ManualHQWorkflow\
    ├── --FSTB-SubtitleGenerator.override.config  (Expect timings in manual-edit file, clone it as `timings`, execute singlevad-ai, clone it as `voice-texts`, then do visual analysis, AI translations, and arbiter workflow)
    └── A_Scene_I_Like_Video\
        └── A_Scene_I_Like.mp4

│
└── AutomaticHQWorkflow\
    ├── --FSTB-SubtitleGenerator.override.config  (clone full-ai as `timings` and `voice-texts` then do visual analysis, AI translations, and arbiter workflow)
    └── A_Scene_I_Like_Video\
        └── A_Scene_I_Like.mp4
</pre>

**How it works for `MyNewScene.mp4`:**
1.  **Load Base:** The tool loads the main template. All workers are off.
2.  **Scan Path:** It enters the `Staging` folder.
3.  **Apply Override:** It finds the `override.config` inside `Staging`. This file's settings are merged. The workers for `full-whisper` and `full_google` are now enabled.
4.  **Result:** The tool runs the simple, fast "Staging" workflow.

**How it works for `A_Scene_I_Like.mp4`:**
1.  **Load Base:** The tool loads the main template. All workers are off.
2.  **Scan Path:** It enters the `HQWorkflow` folder.
3.  **Apply Override:** It finds the override file inside `HQWorkflow`. This file enables a completely different set of workers (`full-ai`, `visual-analyst`, `maverick`, `naturalist`, `arbitrer`, etc.).
4.  **Result:** The tool runs the comprehensive, high-quality "HQ" workflow.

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

*   **Sequential Execution:** The workers are executed **strictly in the order they are listed** in the array. This is fundamental. A worker who needs data from another worker must be placed *after* it in the list.

*   **Producer/Consumer Model:** The entire system is built on a principle where workers **produce** data (collections of timed items with metadata) and other workers **consume** that data by referencing it.

    For example, here is a simplified data flow:
    1.  An `AudioExtractorFromVideo` worker **produces** an audio track and gives it the `AudioExtractionId: "audio"`.
    2.  A `TranscriberAudioFull` worker **consumes** the audio track by referencing `SourceAudioId: "audio"`. It then **produces** a transcription object with `TranscriptionId: "full-whisper"`. The items inside this object contain the actual transcribed words in a metadata field named `VoiceText`.
    3.  A `TranscriberImageAI` worker (configured as `on-screen-text`) is set to **consume** timed items that have a `GrabOnScreenText` metadata field (which you add manually). It then **produces** a new transcription object (`TranscriptionId: "onscreentext"`) where its items have the OCR result stored in an `OnScreenText` metadata field.
    4.  Finally, a `TranslatorGoogleV1API` worker **consumes** the `full-whisper` transcription. It is configured to look inside the items for metadata fields like `VoiceText` (or `OnScreenText`), translate their values, and then **produce** a new translation object where its items have the result stored in a `TranslatedText` metadata field.

This chain of dependencies, linking producers and consumers via unique IDs and specific metadata keys, is what forms the workflow.

The workers fall into four main categories, each with its own detailed configuration page:
*   **[Audio Extractors](SubtitleConfigWorkersAudioExtractors)**: Extract and process audio from the video.
*   **[Transcribers](SubtitleConfigWorkersTranscribers)**: Generate text and metadata from audio, video, or files.
*   **[Translators](SubtitleConfigWorkersTranslators)**: Translate text generated by transcribers.
*   **[Outputs](SubtitleConfigWorkersOutputs)**: Generate the final `.srt` files and other reports.