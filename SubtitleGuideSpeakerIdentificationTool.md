# Speaker Identification Tool

The Speaker Designation Tool is an interactive utility within the FunscriptToolbox subtitle workflow. Its purpose is to allow for the quick and accurate assignment of speakers to subtitle lines in videos with multiple characters. This process, known as speaker identification, is vital for providing the AI with the context needed to generate high-quality translations with consistent character voices.

### Interface Overview

The tool is designed for an efficient, keyboard-driven workflow. Here is a breakdown of the main components:

<img width="1378" height="790" alt="image" src="https://github.com/user-attachments/assets/48fc4706-3be6-4038-ab9d-6e904da537b1" />

1.  **Speaker Management (Left Panel):** This area lists all potential speakers identified from your `{OngoingSpeakers}` tags. You can see the validation progress for each and assign a custom hotkey.
2.  **Video Display (Center):** This shows the video, which will loop over the current subtitle segment you need to identify.
3.  **Information Panel (Below Video):** Displays the timing, potential speakers for the current segment, and its index number.
4.  **Action Buttons (Bottom):** These are the controls you will use to perform the validation.

---

### The Validation Workflow

🧑‍💻 **Your Task:**

1.  When the window opens, first review the speaker list on the left. Click **"Assign Key"** next to any speaker to set a convenient hotkey for them.
    <details>
    <summary>Tip: Use ergonomic hotkeys for faster validation.</summary>
    <br>
    If a scene involves two main characters, one physically on the left and one on the right, consider remapping their keys to the <b>Left Arrow</b> and <b>Right Arrow</b> keys. This can make the process much faster and more intuitive than using number keys.
    </details>

2.  Click the red **"Start Validation (All)"** button to begin.

3.  The video will begin looping over the first unassigned subtitle.
    *   **Important Note:** Due to a current bug, the video may not start playing automatically on the very first loop. **You will need to press the Spacebar once to pause and again to unpause to get it started.** This is only necessary for the first subtitle.

4.  As the video loops, watch and listen to identify who is speaking.
5.  Press the assigned hotkey for the correct speaker. The tool will automatically save your choice (and save it to files every 10 choices) and advance to the next unassigned subtitle, which will begin looping.
6.  Repeat this process until all ambiguous subtitles have been assigned. The progress bar at the bottom will show how many are left.

---

### Action Button Reference

*   **Skip (S):** Ignores the current subtitle, leaving it unassigned. You can come back to it later if needed.
*   **Apply Manual (M):** Use this if you need to assign a speaker that isn't in the list. For example, this is useful for lines where everyone speaks at once. Type the new speaker name (e.g., "Everyone") into the "Manual Override" text box and click this button.
*   **Undo (Ctrl+Z):** Reverts your last speaker assignment.
*   **Play (Space):** Toggles play/pause for the current video loop.
*   **Extend Duration:** If the current loop is too short and you need more context, this button extends the playback loop by 0.5 seconds at both the start and the end. You can click it multiple times.