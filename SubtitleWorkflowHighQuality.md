# High‐Quality Subtitle Workflow

This guide outlines the recommended multi-stage process for using the FunscriptToolbox subtitle engine to transform a raw video file into a polished, professional-grade subtitle file.

> **A Note on Multi-Part Videos:** If your video is split into multiple files (e.g., `part-a`, `part-b`), the best way to process them is by creating a simple **`.vseq`** file. This text file lists all the parts in order and allows the tool to treat them as a single, continuous video. This ensures the AI has full context of the entire scene, leading to better translations, and the tool will automatically handle splitting the final subtitles for you. For detailed instructions, please see the **[[Handling Multi-Part Videos|SubtitleGuideHandlingMultiPartVideos]]** guide.

The core philosophy is to combine the strengths of automated tools (like local transcription) with the contextual understanding of AI models, while always providing opportunities for crucial manual review and correction. This is not a simple one-click solution, but a semi-automated pipeline that gives you control at critical stages to ensure the highest quality output.

The process is iterative, involving a sequence of running the tool and performing manual refinement. Each run processes the output of the previous stage, getting progressively closer to the final product. While there are several stages, the manual steps are designed to be quick and focused, providing the essential human guidance that elevates the final subtitles from "good enough" to "excellent."

The entire process is visualized in the text-based flowchart below, which can be used to generate a graphic. This guide will walk you through each stage in detail.

### Detailed Workflow Chart

```
[START]
  |
  +-> Input: [Video File (e.g., my-video.mp4)]
  |
  +-> [ACTION: RUN TOOL 1]
  |    |
  |    +--⚙️ Audio Extraction -> [my-video.wav (Cleaned Audio)]
  |    +--⚙️ Full Transcription & Translation
  |
  +-> Output: [my-video.perfect-vad-potential.srt]
  |
  +-> [MANUAL STEP 1: Create Master Timing Track]
  |    |
  |    +--🧑‍💻 Open .srt in Subtitle Edit
  |    +--🧑‍💻 (Optional) Load cleaned .wav for clearer waveform
  |    +--🧑‍💻 Refine Timings (Add, Adjust, Split, Merge, Delete)
  |    +--🧑‍💻 Add Metadata Tags ({OngoingSpeakers}, {GrabOnScreenText}, etc.)
  |
  +-> Output: [my-video.perfect-vad.srt (The "Ground Truth" file)]
  |
  +-> [ACTION: RUN TOOL 2]
  |    |
  |    +--⚙️ Imports Timings from perfect-vad.srt
  |    +--⚙️ Performs Multiple Transcriptions (singlevad, mergedvad, onscreentext)
  |    +--⚙️ Performs Visual Analysis (visual-analyst)
  |    +--⚙️ Speaker Pre-validation (Auto-resolves where possible)
  |
  +-> Output: [my-video.wip-metadatas.srt] & Internal Speaker Data
  |
  +-> [MANUAL STEP 2: Speaker Identification (if needed)]
  |    |
  |    +--🧑‍💻 Use the "Speaker Identification Tool" to assign speakers
  |
  +-> [OPTIONAL MANUAL STEP 3: Review & Correct AI Metadata]
  |    |
  |    +--🧑‍💻 Backup 'perfect-vad.srt'
  |    +--🧑‍💻 Rename 'wip-metadatas.srt' to 'perfect-vad.srt'
  |    +--🧑‍💻 Edit metadata values directly in Subtitle Edit (Do Not Change Timings)
  |
  +-> Input for next step: [The final, possibly user-corrected, perfect-vad.srt]
  |
  +-> [ACTION: RUN TOOL 3]
  |    |
  |    +--⚙️ Generates Persona-Based Translations (naturalist, maverick)
  |    +--⚙️ Aggregates all transcriptions and translations
  |    +--⚙️ AI Arbitration (Selects best text, merges, deletes, formats)
  |
  +-> Output: [my-video.final-arbitrer-choice.srt]
  |
  +-> [MANUAL STEP 4: The Final Polish]
  |    |
  |    +--🧑‍💻 Open final .srt in Subtitle Edit
  |    +--🧑‍💻 Perform final review and make stylistic/grammatical corrections
  |
  +-> [FINISH] -> Output: [Final, Polished .srt file]
```

## The Core Workflow: A Step-by-Step Guide

The recommended process is a sequence of running the tool and performing manual refinement. Each run of the tool processes the output of the previous stage, getting progressively closer to the final subtitle.

### Step 1: Initial Transcription & VAD Generation

This first stage creates a rough draft of the subtitles, focusing on getting all the spoken words down and providing a basic translation.

**🧑‍💻 Your Task:**
1.  Place your video file (e.g., `my-video.mp4`) in the working directory.
2.  Run the `FSTB-CreateSubtitles.bat` script.

**⚙️ What the Tool Does:**
1.  **Audio Extraction:** An audio track is extracted from your video file. (See [Audio Extractors](SubtitleConfigWorkersAudioExtractors) for details).
2.  **Full Transcription:** The entire audio track is transcribed using a local Whisper model (`full-whisper`). This generates text with word-level timings.
3.  **Basic Translation:** The transcribed text is translated using the Google Translate API (`full-whisper_google`) to provide context for the next step.
4.  **Output:** The tool generates a file named `my-video.perfect-vad-potential.srt`.

---

### Step 2: Creating the Master Timing Track (Manual)

This is the most critical manual step in the workflow. The file you create here, `my-video.perfect-vad.srt`, serves as the definitive timing guide—the "ground truth"—for all subsequent, more advanced processing. Precision at this stage is the key to achieving a high-quality final product.

#### Getting Started in Subtitle Edit
Your first action is to open the `my-video.perfect-vad-potential.srt` file in your subtitle editor (this guide assumes you are using Subtitle Edit). When you open the `.srt` file, Subtitle Edit will automatically detect and load the corresponding video file (e.g., `my-video.mp4`) and display its audio waveform.

> **Working with `.vseq` Projects**
>
> If you started your project with a `.vseq` file, you will now have **multiple** `.perfect-vad-potential.srt` files—one for each video part. You will need to edit all of these files.
>
> It is essential to treat them as a **single, continuous timeline**. The tool understands the sequence, so context you provide in one file will carry over to the next.
>
> *   **Persistent Metadata:** Context tags like `{OngoingSpeakers}` or `{OngoingContext}` only need to be placed at the beginning of the relevant scene, even if that scene spans multiple files. For example, if you set `{OngoingSpeakers: Hana, Ena}` in the first subtitle of `part-a.srt`, that context will remain active for `part-b.srt` and `part-c.srt` until you explicitly change it.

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

   > **Important:** Notice that several key tags start with the prefix `Ongoing`. This is not just a naming convention; it triggers a special behavior in the tool that allows context to be carried forward automatically across the entire video, even between different processing batches sent to the AI. For a detailed explanation, please read the **[[Special Metadata section of the Core Concepts guide|SubtitleCoreConcepts]]**.

3.  **Save Your Work.** Once you are satisfied with the timings and have added the necessary metadata, save the file as **`my-video.perfect-vad.srt`**. The tool will automatically detect this file on the next run and proceed to the next stage of the workflow.

---

### Step 3: Deep Analysis & AI Processing

With the master timing track from your `perfect-vad.srt` file established, the tool is now ready to perform a much more detailed and context-aware analysis.

🧑‍💻 **Your Task:**
1.  Simply run the `FSTB-CreateSubtitles.bat` script again.

    <details>
    <summary><b>Troubleshooting: What if an AI worker fails?</b></summary>
    <br>
    During this step, several AI-powered workers run (<code>singlevad</code>, <code>visual-analyst</code>, etc.). Occasionally, an AI might return a response with a syntax error. If this happens, the tool will pause and create a <code>.txt</code> file in your project folder for you to correct.

    For a complete guide on how to resolve these errors, please see the **[Troubleshooting section of The AI Process](SubtitleConfigInfraAIProcess)**.
    </details>

⚙️ **What the Tool Does:**
The script will now perform a series of automated tasks that build upon your manual timing work:
1.  **Imports Timings:** The tool reads your manually perfected `my-video.perfect-vad.srt` file to use as the ground truth for all subsequent actions.
2.  **Performs Multiple Transcriptions:** Based on your timings, it runs several specialized transcription workers. Each provides a different "take" on the audio, giving the final AI more data to work with. (See [Transcribers](SubtitleConfigWorkersTranscribers) for more details).
    *   `singlevad`: Transcribes each subtitle's audio chunk individually using an AI model for high accuracy.
    *   `mergedvad`: Provides an alternative transcription by stitching audio chunks together with small silent gaps and transcribing them as a single file. This method can serve as a useful backup in cases where the `singlevad` AI struggles with a particular segment.
    *   `onscreentext`: If you used the `{GrabOnScreenText}` tag, the tool takes a screenshot at that time and sends it to an AI to perform Optical Character Recognition (OCR).
    *   `visual-analyst`: Takes a screenshot from the middle of each subtitle where someone is speaking to analyze the scene. It generates detailed metadata about character poses, appearance, environment, and, through the `TranslationAnalysis` field, provides direct guidance to the translator on tone and subtext based on the speaker's non-verbal cues. This visual context is invaluable for the final translation phase.
4.  **`validated-speakers` Pre-validation:** Before prompting you for any input, the tool intelligently minimizes your workload. It will automatically skip the interactive step entirely if there's no ambiguity (e.g., only one speaker is ever listed). It also attempts to auto-resolve speakers where possible, leaving you to validate only the truly ambiguous lines.

#### Post-Processing: Speaker Identification

🧑‍💻 **Your Task:**

1. After the script has finished its automated analysis, **if there are still subtitles with ambiguous speakers to be validated,** the interactive **[Speaker Identification Tool](SubtitleGuideSpeakerIdentificationTool)** will launch.

Your task is to use the tool to assign the correct speaker to each remaining line. Click the link for a full guide.

---

### Step 4 (Optional): Manual Metadata Review & Override

After Step 3, the tool has generated a wealth of detailed information from its various analysis workers (`singlevad`, `visual-analyst`, etc.). While often accurate, AIs can sometimes make mistakes (e.g., misinterpreting a character's expression or an action). This optional step gives you a chance to review and manually correct any AI-generated metadata before it's used in the final translation.

This is an advanced step. For most projects, you can skip this and proceed directly to Step 5.

⚙️ **What the Tool Does:**
*   During Step 3, the tool generates a file called `my-video.wip-metadatas.srt`. This file contains a comprehensive dump of all the information gathered for each timed segment, including every piece of metadata from every worker.

🧑‍💻 **Your Task:**
Instead of copy-pasting corrections, you will replace your master timing file with this detailed metadata file, edit it in place, and let the tool use your corrected version as the new source of truth.

1.  **Prepare the Files:** In your file explorer, perform these two renames:
    *   First, rename `my-video.perfect-vad.srt` to **`my-video.perfect-vad.srt.backup`**. This preserves your original, just in case.
    *   Next, rename `my-video.wip-metadatas.srt` to **`my-video.perfect-vad.srt`**. You are promoting the metadata file to be the new master file.

2.  **Review and Edit:** Open the newly renamed `my-video.perfect-vad.srt` in Subtitle Edit. Each subtitle will now be filled with all the metadata collected for that time segment. Your goal is to find any values you want to correct and edit them directly in the subtitle's text field.

    **Important:** Do not change the subtitle timings (start time or end time). The entire workflow relies on these exact `StartTime` values to link data across different workers. Modifying them will break these connections and cause errors in the next step.

3.  **Save Your Changes:** Once you're done, simply save the file.

<details>
<summary>Example: Correcting a Visual Analysis Error</summary>
<br>
After renaming the files, you open the new <code>my-video.perfect-vad.srt</code>. A subtitle at <code>00:10:25.000</code> might look like this in Subtitle Edit:
<pre>
[singlevad] {VoiceText:What are you looking at?}
[validated-speakers] {Speaker:Hana}
[visual-analyst] {ParticipantsPoses:<b>Hana is smiling while looking at the camera.</b>}
[visual-analyst] {TranslationAnalysis:Her smiling expression suggests her question is playful and teasing.}
</pre>
You watch the video and notice she is actually frowning. You can edit the text directly in the subtitle editor to correct not only the pose but also the now-incorrect analysis:
<pre>
[singlevad] {VoiceText:What are you looking at?}
[validated-speakers] {Speaker:Hana}
[visual-analyst] {ParticipantsPoses:<b>Hana is frowning while looking away from the camera.</b>}
[visual-analyst] {TranslationAnalysis:<b>Her frowning expression suggests her question is confrontational, not playful.</b>}
</pre>
When you save the file, your manual corrections are locked in. The tool will now use your more accurate descriptions in the final translation step, leading to a much better result.
</details>

When you run the tool again, it will read this heavily-annotated `perfect-vad.srt` file as its new "ground truth." Because the original timing information is preserved, the workflow continues seamlessly, but now using your manual corrections to override the initial AI-generated data.

---

### Step 5: AI Translation & Arbitration

This is the final automated stage, where the tool uses multiple AI "personas" to generate translation options and then an "Arbitrer" to select, refine, and format the best possible result.

🧑‍💻 **Your Task:**
*   Run the `FSTB-CreateSubtitles.bat` script again.

    <details>
    <summary><b>Troubleshooting: What if an AI translator or the arbitrer fails?</b></summary>
    <br>
    Like in previous stages, the AI workers in this step (<code>naturalist</code>, <code>maverick</code>, <code>arbitrer</code>) can sometimes produce a response with a syntax error. If this occurs, the tool will create a <code>.txt</code> file for you to fix.

    The process is the same as before. For a full explanation, please refer to the **[Troubleshooting section of The AI Process](SubtitleConfigInfraAIProcess)**.
    </details>

⚙️ **What the Tool Does:**
This step involves a sophisticated multi-part process:

1.  **Persona-Based Translation:** The tool first generates several different English translations for the transcribed text using AI translators with distinct "personalities." The default configuration includes:
    *   `naturalist`: Aims for a translation that is faithful to the original text but uses natural, everyday English.
    *   `maverick`: A more creative persona that considers the overall scene context (including your corrections from Step 4) and is willing to deviate from a literal translation to deliver more impactful or character-appropriate dialogue.
    *   *(You can define your own translator personas in the config file. See [Translators](SubtitleConfigWorkersTranslators) for more info.)*

2.  **Candidate Aggregation:** The `candidates-digest` worker collects all the different translations (`naturalist`, `maverick`, etc.) and all the original transcriptions for each timed segment.

3.  **AI Arbitration:** The `arbitrer` worker receives all this information. It acts as a final editor with a strict set of rules to:
    *   **Select the Best Translation:** It chooses the best option from the candidates provided, following a user-defined order of preference.
    *   **Enforce Subtitle Constraints:** It ensures the final text adheres to technical limits (e.g., maximum two lines, character limits per line).
    *   **Add Line Breaks:** It strategically inserts line breaks (`\n`) for readability.
    *   **Merge & Delete:** It intelligently merges consecutive lines that form a single sentence and deletes subtitles that are redundant or unnecessary (e.g., simple moans). AutoMergeOn/AutoDeleteOn property needs to be specified for those changes to be automated.

4.  **Output:** The tool generates the file `my-video.final-arbitrer-choice.srt`. This file represents the AI's best effort at a polished, technically correct final subtitle.

---

### Step 6: The Final Polish (Manual)

The AI has done its best, and the result is often very close to perfect. This final manual step is your chance to apply the finishing touches.

**🧑‍💻 Your Task:**
1.  Open `my-video.final-arbitrer-choice.srt` in your subtitle editor.
2.  Read through the subtitles, making any final corrections for grammar, style, or flow.
3.  Save the file as your final subtitle (e.g., `my-video.srt`).

Congratulations! You have completed the high-quality subtitle workflow.
