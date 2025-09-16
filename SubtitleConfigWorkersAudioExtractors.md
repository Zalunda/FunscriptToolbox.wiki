# Configuration: Workers: Audio Extractors

Audio Extractor workers are the foundational first step in the subtitle generation pipeline. Their primary role is to extract an audio stream from the source video and convert it into a standardized format (16kHz mono PCM) that all subsequent transcription and analysis workers rely on.

They can also be "chained" together to create modified versions of an audio track, such as a "cleaned-up" version with noise reduction and volume normalization, which is particularly useful for improving the waveform display in subtitle editors.

Every audio track produced by an extractor is given a unique `AudioExtractionId`. Other workers, such as [Transcribers](SubtitleConfigWorkersTranscribers), will use this ID to specify which audio track they should process.

### Configuration Structure

In your configuration file, Audio Extractors are defined within the main `Workers` array.

```json
{
    //...
    "Workers": [
        {
            "$type": "AudioExtractorFromVideo",
            "AudioExtractionId": "audio-raw",
            // ... other parameters
        },
        {
            "$type": "AudioExtractorFromPcm",
            "AudioExtractionId": "audio-clean",
            "SourceAudioId": "audio-raw",
            // ... other parameters
        }
    ]
}
```

### Common Parameters

The following parameters are available for all Audio Extractor types:

*   `AudioExtractionId` **(required)**: A unique string identifier for the audio track this worker produces. This ID is how other workers will reference and use this specific audio output.
*   `Enabled` (_default: `false`_): A boolean flag to enable or disable the worker. If disabled, the tool will skip this audio extraction process entirely.
*   `CanBeUpdated` (_default: `false`_): If set to `true`, this worker will re-run every time, even if its output already exists. This isn't really useful for audio extraction.

---

## Audio Extractor Types

### AudioExtractorFromVideo

*   **Description:** This is the most fundamental extractor. It reads the source video file, extracts its primary audio stream, and converts it into the standard PCM format.
*   **Use Case:** This should almost always be the first worker in your configuration, as it provides the initial audio source for all other processes.

**Example:**
```json
{
    "$type": "AudioExtractorFromVideo",
    "Enabled": true,
    "AudioExtractionId": "audio",
    "FfmpegParameters": "",
    "SaveAsFileSuffixe": null
}
```

**Parameters:**
*   `FfmpegParameters` (_default: `""`_): An optional string containing command-line parameters to be passed to FFmpeg during the extraction. This is typically used to apply audio filters (`-af`). For example, you could apply a simple noise reduction filter here.
*   `SaveAsFileSuffixe` (_default: `null`_): If you provide a file suffix (e.g., `.wav`), the tool will save a copy of the extracted PCM audio as a standalone file (e.g., `my-video.wav`). This is useful for debugging or for loading the cleaned audio into a subtitle editor.

---

### AudioExtractorFromPcm

*   **Description:** This extractor takes an *existing* audio extraction (one that has already been converted to PCM) and applies further FFmpeg processing to it, creating a new, modified version.
*   **Use Case:** The primary use for this is creating a "cleaned-up" version of the audio specifically for improving the waveform display in Subtitle Edit. By applying filters like highpass, lowpass, and loudness normalization, you can generate a waveform where speech is much more distinct from background noise.

**Example (from the default config):**
```json
{
    "$type": "AudioExtractorFromPcm",
    "Enabled": true,
    "AudioExtractionId": "audio-clean-waveform",
    "SourceAudioId": "audio",
    "FfmpegParameters": "-af \"highpass=f=300,lowpass=f=3500,loudnorm=I=-16:TP=-1\"",
    "SaveAsFileSuffixe": ".wav"
}
```

**Parameters:**
*   `SourceAudioId` **(required)**: The `AudioExtractionId` of a previously defined audio extractor. This tells the worker which audio track to use as its input.
*   `FfmpegParameters` (_default: `""`_): A string of FFmpeg parameters to apply to the source PCM audio. The example above uses a chain of filters to isolate vocal frequencies and normalize volume, which is ideal for creating a clear waveform.
*   `SaveAsFileSuffixe` (_default: `null`_): As with the other extractor type, you can use this to save the resulting processed audio as a standalone file. For a waveform-cleaning worker, setting this to `.wav` is highly recommended.