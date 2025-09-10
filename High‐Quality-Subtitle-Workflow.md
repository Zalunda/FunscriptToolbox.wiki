# High-Quality Subtitle Workflow

Welcome to the subtitle generation engine for FunscriptToolbox! This tool is designed not as a simple one-click solution, but as a powerful, semi-automated pipeline that gives you control at critical stages to ensure the highest quality output.

The core philosophy is to combine the strengths of automated tools (like local transcription with Whisper) with the advanced contextual understanding of large AI models, while always allowing for crucial manual review and correction. This guide will walk you through the recommended multi-stage workflow to take a video file and produce a polished, high-quality subtitle file.

While the process involves several steps, many are fully automated. The manual steps are designed to be quick and focused, providing the essential human guidance that elevates the final product from "good enough" to "excellent."

## The Core Workflow: A Step-by-Step Guide

The recommended process is a sequence of running the tool and performing manual refinement. Each run of the tool processes the output of the previous stage, getting progressively closer to the final subtitle.

### Step 1: Initial Transcription & VAD Generation

This first stage creates a rough draft of the subtitles, focusing on getting all the spoken words down and providing a basic translation.

**🧑‍💻 Your Task:**
1.  Place your video file (e.g., `my-video.mp4`) in the working directory.
2.  Run the `FSTB-CreateSubtitles.bat` script.

**⚙️ What the Tool Does:**
1.  **Audio Extraction:** An audio track is extracted from your video file. (See [[Audio Extraction]] for details).
2.  **Full Transcription:** The entire audio track is transcribed using a local Whisper model (`full-whisper`). This generates text with word-level timings.
3.  **Basic Translation:** The transcribed text is translated using the Google Translate API (`full-whisper_google`) to provide context for the next step.
4.  **Output:** The tool generates a file named `my-video.perfect-vad-potential.srt`.

---

### Step 2: Creating the Master Timing Track (Manual)

This is the most critical manual step in the workflow. The file you create here, `my-video.perfect-vad.srt`, serves as the definitive timing guide—the "ground truth"—for all subsequent, more advanced processing. Precision at this stage is the key to achieving a high-quality final product.

#### Getting Started in Subtitle Edit
Your first action is to open the `my-video.perfect-vad-potential.srt` file in your subtitle editor (this guide assumes you are using Subtitle Edit). When you open the `.srt` file, Subtitle Edit will automatically detect and load the corresponding video file (e.g., `my-video.mp4`) and display its audio waveform.

<details>
<summary>Tip: What to do if the waveform is unclear or "mangled"</summary>
<br>
Sometimes, the audio waveform from the original video can be noisy, making it difficult to see exactly where speech begins and ends. To help with this, the tool generates a cleaned-up audio file: <code>my-video.wav</code>. This file has been processed to reduce background noise and normalize volume, providing a much clearer waveform for precise timing.

<img width="434" height="305" alt="A comparison showing a noisy waveform on top and a clean, processed waveform below." src="https://github.com/user-attachments/assets/ce1fbdc7-6d20-43a1-bccd-e7c0afb656b4" />

To switch to this improved waveform, simply drag the <code>my-video.wav</code> file and drop it directly onto the waveform display area in Subtitle Edit. This will replace the audio and waveform without affecting the video playback.
</details>

#### Refining Timings and Adding Metadata

With the project loaded in Subtitle Edit, you can now begin the refinement process.

🧑‍💻 **Your Task:**
1.  **Adjust the Subtitle Structure.** Go through the subtitle list and perform the following essential editing actions:
    *   **Add** any missing subtitles. This is necessary for two main reasons:
        *   **On-Screen Text:** Whisper cannot "hear" text that appears on screen (like narration on a black screen). You must manually create a new subtitle that spans the duration the text is visible. Set the text of this new subtitle to `{GrabOnScreenText}`. The tool will use this tag to perform OCR in the next step.
        *   **Missed Dialogue:** Occasionally, Whisper might miss a short or quiet line of dialogue. Create a new subtitle with the correct timing for the missed line. The text you enter doesn't need to be perfect; the main goal is to create a timed segment that will be re-transcribed with higher accuracy later.
    *   **Adjust** the start and end times of existing subtitles to tightly match the spoken dialogue in the waveform.
    *   **Split** long subtitles into smaller, more readable chunks.
    *   **Merge** subtitles that are part of the same sentence and are very close together.
    *   **Delete** any unnecessary subtitles that correspond to non-speech sounds (e.g., moans, heavy breathing, background noise).

2.  **Add Contextual Metadata.** Add the following special tags to the text of certain subtitles to guide the AI.
    *   `{OngoingContext}`: On the first subtitle of a scene, provide a brief, general description of the setting. The `visual-analyst` will fill in the details later. However, if you plan to disable the `visual-analyst` worker to save API costs, you should provide a more detailed description here. Example: `{OngoingContext: The scene takes place in a bedroom.}`
    *   `{VisualTraining}`: If you are using the `visual-analyst` with multiple characters, this tag is essential for helping the AI distinguish between them. On at least one subtitle where the characters are clearly visible, add this tag with a brief description. For example: `{VisualTraining: Hana is on the left with long hair; Ena is on the right wearing glasses.}`
    *   `{OngoingSpeakers}`: **This tag is essential for identifying the active speakers and should always be used.** It tells the tool who is currently speaking, which makes the optional 'Interactive Speaker Validation' step much faster and more accurate. You must add this tag to the first subtitle of a new scene and update it anytime the group of active speakers changes.
        <details>
        <summary>Tip: Here's how to handle the different speaker scenarios.</summary>

          *   **Case 1: Single Speaker for the Entire Video**
              If the same person speaks throughout, you only need to add the tag once on the very first subtitle.
              *   Example: `{OngoingSpeakers: Woman}`
              *   Or with a name: `{OngoingSpeakers: Hana}`

          *   **Case 2: Consistent Group of Speakers**
              If the same group of people is present for the whole video, list all their names, separated by commas. Again, you only need to set this once on the first subtitle.
              *   Example: `{OngoingSpeakers: Hana, Ena}`

          *   **Case 3: Speakers Change During the Video**
              This is where updating the tag is most important. Place a new `{OngoingSpeakers}` tag on the first subtitle where the group of active speakers changes.

              For example, if a scene progresses like this:
              1.  *Start of video:* Hana and Ena are talking.
              2.  *At 5 minutes:* Ena leaves, and only Hana is talking.
              3.  *At 10 minutes:* Ena returns, and a new character, Yui, joins them.

              You would tag your subtitles as follows:
              *   **Subtitle #1 (Time 00:00:01.000):** `Good morning.{OngoingSpeakers: Hana, Ena}`
              *   ... (many subtitles with both Hana and Ena speaking) ...
              *   **Subtitle #150 (Time 00:05:03.000):** `Now that she's gone...{OngoingSpeakers: Hana}` *(This is the first line after Ena leaves)*
              *   ... (many subtitles with only Hana speaking) ...
              *   **Subtitle #310 (Time 00:10:01.000):** `We're back!{OngoingSpeakers: Hana, Ena, Yui}` *(This is the first line after the group changes again)*
        </details>

3.  **Save Your Work.** Once you are satisfied with the timings and have added the necessary metadata, save the file as **`my-video.perfect-vad.srt`**. The tool will automatically detect this file on the next run and proceed to the next stage of the workflow.

---

### Step 3: Deep Analysis & AI Processing

With the master timing track from your `perfect-vad.srt` file established, the tool is now ready to perform a much more detailed and context-aware analysis.

🧑‍💻 **Your Task:**
1.  Simply run the `FSTB-CreateSubtitles.bat` script again.

⚙️ **What the Tool Does:**
The script will now perform a series of automated tasks that build upon your manual timing work:
1.  **Imports Timings:** The tool reads your manually perfected `my-video.perfect-vad.srt` file to use as the ground truth for all subsequent actions.
2.  **Performs Multiple Transcriptions:** Based on your timings, it runs several specialized transcription workers. Each provides a different "take" on the audio, giving the final AI more data to work with. (See [[Transcribers]] for more details).
    *   `singlevad`: Transcribes each subtitle's audio chunk individually using an AI model for high accuracy.
    *   `mergedvad`: Provides an alternative transcription by stitching audio chunks together with small silent gaps and transcribing them as a single file. This method can serve as a useful backup in cases where the `singlevad` AI struggles with a particular segment.
    *   `onscreentext`: If you used the `{GrabOnScreenText}` tag, the tool takes a screenshot at that time and sends it to an AI to perform Optical Character Recognition (OCR).
    *   `visual-analyst`: Takes a screenshot from the middle of each subtitle where someone is speaking to analyze the scene. It generates detailed metadata about character poses, appearance, environment, and, through the `TranslationAnalysis` field, provides direct guidance to the translator on tone and subtext based on the speaker's non-verbal cues. This visual context is invaluable for the final translation phase.
4.  **`validated-speakers` Pre-validation:** Before prompting you for any input, the tool intelligently minimizes your workload. It will automatically skip the interactive step entirely if there's no ambiguity (e.g., only one speaker is ever listed). It also attempts to auto-resolve speakers where possible, leaving you to validate only the truly ambiguous lines.

#### Post-Processing: Speaker Identification

🧑‍💻 **Your Task:**

1. After the script has finished its automated analysis, **if there are still subtitles with ambiguous speakers to be validated,** the interactive **[[Speaker Identification Tool]]** will launch.

Your task is to use the tool to assign the correct speaker to each remaining line. Click the link for a full guide.

---
