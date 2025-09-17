# Configuration: Workers: Translators

Translator workers are the components responsible for translating text from one language to another. In the modern workflow, they are powerful consumers capable of gathering timed metadata from **one or more** `Transcription` objects and using that rich context to produce a `Translation` object as their output.

### Configuration Structure

Translators are defined within the main `Workers` array, and like all workers, they are executed in the order they are listed.

```json
{
    //...
    "Workers": [
        {
            "$type": "TranslatorGoogleV1API",
            "TranslationId": "full_google",
			"TranscriptionId": "full",
            // ... other parameters
        },
        {
            "$type": "TranslatorAI",
            "TranscriptionId": "translated-texts_maverick",
            // ... other parameters
        }
    ]
}
```

### Common Parameters

The following parameters are available for all Translator types:

*   `TranslationId` **(required)**: A unique string identifier for the translation this worker produces. This ID is how its output is referenced.
*   `Enabled` (_default: `false`_): A boolean flag to enable or disable the worker.
*   `TargetLanguage` (_default: `English`_): The language to translate the text into.
*   `ExportMetadataSrt` (_default: `false`_): If `true`, the tool will generate a debug `.srt` file (e.g., `my-video.Worker.translated-texts_maverick.srt`) containing the output of this worker.

---
## Translator Types

### TranslatorGoogleV1API
*   **Description:** A simple, non-configurable translator that uses the Google Translate API.
*   **Use Case:** Ideal for generating the initial, rough English translation.

**Parameters:**
*   `TranscriptionId` **(required)**: The ID of the source `Transcription` that this worker will translate.
*   `MetadataNeeded` **(required)**: The metadata key containing the source text to be translated (e.g., `VoiceText`).
*   `MetadataProduced` **(required)**: The metadata key where the translated text will be stored (e.g., `TranslatedText`).

`* * *`

### TranslatorAI
*   **Description:** This is the advanced, highly configurable translator that uses an AI model to perform the translation. It can be provided with rich contextual information, allowing it to generate far more nuanced and accurate results than a simple machine translation service.
*   **Use Case:** This is the engine behind the `naturalist`, `maverick`, and `arbitrer` personas in the [High-Quality Subtitle Creation Workflow](SubtitleCreationWorkflow).

**Example (`maverick` persona):**
```json
{
    "$type": "TranslatorAI",
    "TranslationId": "translated-texts_maverick",
    "Engine": {
        "$type": "AIEngineAPI",
        // ... see AIEngine docs
    },
    "Metadatas": {
        "TimingsSource": "timings",
        "Sources": "on-screen-texts,voice-texts,speakers,visual-analysis,manual-input"
    },
    "Options": {
        // ... see AIOptions docs
    },
    "AutoMergeOn": "[!MERGED]",
    "AutoDeleteOn": "[!UNNEEDED]"
}
```
**Parameters:**
*   `Engine` **(required)**: The `AIEngine` configuration for the AI API.
*   `Metadatas` **(required)**: A [Metadata Aggregation](SubtitleConfigInfraAIProcess) object to get timings and contextual data.
*   `Options` **(required)**: The `AIOptions` object to control prompt assembly and batching.
*   `AutoMergeOn` (_optional_): A string that acts as a post-processing trigger. This parameter is designed to automatically handle the `[!MERGED]` flag produced by the `arbitrer` AI. After the AI response is received, if an item's translated text contains this exact string, the tool will merge that item's timing with the previous item and discard the text.
*   `AutoDeleteOn` (_optional_): A string that acts as a post-processing trigger, designed to handle the `[!UNNEEDED]` flag from the `arbitrer`. If an item's translated text contains this exact string, the tool will delete the entire item from the final output.