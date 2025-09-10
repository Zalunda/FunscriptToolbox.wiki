# Handling Multi‐Part Videos

Many video releases, particularly in JAV, are split into multiple files (e.g., `my-video-part-a.mp4`, `my-video-part-b.mp4`). While it's possible to process each part as a separate project, this creates a significant problem for AI-driven translation and analysis: **loss of context**.

AI models achieve the best results when they can analyze the entire narrative arc, understand recurring themes, and track character development from beginning to end. When you process files individually, the AI treats the start of Part B as a brand new scene, with no memory of what happened in Part A.

To achieve the highest quality output, it is **strongly recommended** that you merge the video parts into a single file before starting the subtitle workflow.

### The Recommended Workflow: Merge, Process, Split

This workflow ensures the AI has perfect context for the entire video, resulting in more coherent and nuanced translations.

#### Step 1: Merge the Video Files
This is a preparatory step that must be done outside of the subtitle tool. The most reliable way to merge videos without re-encoding (which is fast and preserves quality) is by using **FFmpeg**.

1.  **Create a text file** (e.g., `mylist.txt`) that lists all the video parts you want to merge, in order. The format is `file '[filename]'`.
    ```
    # mylist.txt
    file 'my-video-part-a.mp4'
    file 'my-video-part-b.mp4'
    file 'my-video-part-c.mp4'
    ```
2.  **Run the FFmpeg command** from your terminal in the same directory:
    ```
    ffmpeg -f concat -safe 0 -i mylist.txt -c copy my-video-merged.mp4
    ```
This will create a new file, `my-video-merged.mp4`, containing all parts stitched together.

#### Step 2: Process the Merged Video
Now, simply use the merged file (`my-video-merged.mp4`) as your source video and follow the standard **[High-Quality Subtitle Workflow](SubtitleWorkflowHighQuality)** from start to finish. All of your work—from creating the `.perfect-vad.srt` to the final AI arbitration—will be done on this single, complete file.

#### Step 3: Split the Final Subtitle File
Once you have your final, polished subtitle file (e.g., `my-video-merged.srt`), FunscriptToolbox can automatically split it back into parts that synchronize with the original video files.

Start a command prompt using `--FSTB-GenericCmd.1.1.bat` then run the following command from the command line in your working directory. This single command will process all parts at once.

```FunscriptToolbox.exe as.cfs -i my-video-merged.mp4 -o "my-video-part-*.mp4"```
*   The `-i` flag specifies the source video, whose associated `.srt` file will be used as the master subtitle track.
*   The `-o` flag uses a wildcard (`*`) to specify all the original, shorter video files that should be used as synchronization targets.

The tool will automatically find `my-video-merged.srt` and generate perfectly timed subtitle files for each of the original parts (e.g., `my-video-part-a.srt`, `my-video-part-b.srt`, etc.).

> **⚠️ Warning: Injected Subtitles and Splitting**
> 
> Please be aware that the `SubtitlesToInject` feature (used for adding credits or disclaimers) operates on the single, merged video file *before* the splitting process occurs.
> 
> As a result:
> *   Subtitles injected at the **`Start`** will only appear in the final `.srt` file for the **first part** (e.g., `my-video-part-a.srt`).
> *   Subtitles injected at the **`End`** will only appear in the final `.srt` file for the **last part**.
> 
> If you want these subtitles to appear in every individual video part, you will need to **manually add them** to the `.srt` files for the other parts after the splitting is complete.

---

### Alternative Method: Sequential Summarization (Advanced)

If merging videos is not an option, you can simulate context by manually feeding a summary of previous parts to the AI when processing a new part. This method is **less accurate** and requires significantly more manual work.

The process would look like this:
1.  Process `my-video-part-a.mp4` normally.
2.  After finishing, use an AI to write a concise summary of the plot and character interactions from Part A's subtitles.
3.  When starting the workflow for `my-video-part-b.mp4`, open its `.perfect-vad.srt` file.
4.  On the very first subtitle, add the summary you wrote into the `{OngoingContext}` tag. For example:
    `{OngoingContext: Summary of Part A: Hana and Ena teased their step-brother, leading to...}`
5.  Process Part B. The AI will now have some, but not all, of the context from the previous part.
6.  Repeat this process for subsequent parts, expanding the summary each time (e.g., for Part C, provide a summary of A and B).

While possible, this method is not recommended as the AI is working with a secondhand summary rather than the full, original dialogue, which will limit the quality of its output.