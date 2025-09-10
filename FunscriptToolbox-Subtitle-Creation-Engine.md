Welcome to the FunscriptToolbox subtitle engine! This tool provides a powerful, semi-automated pipeline for creating high-quality subtitles for video files. It combines local automated tools with the advanced contextual understanding of AI models, while providing crucial checkpoints for manual review and correction.

This workflow is highly optimized for interacting with AI models via APIs, which allows for advanced features like AI-powered transcription, on-screen text recognition (OCR), and detailed visual analysis of scenes. While some steps can be adapted for manual chatbot use, you will get the most out of the tool by using API keys.

This guide will walk you through the one-time setup process to get the tool running.

## Initial Setup

Follow these steps to configure the tool and its dependencies.

### Step 1: Install FunscriptToolbox and Dependencies

1.  **Download FunscriptToolbox:** Get the latest version from the [Releases page](https://github.com/Zalunda/FunscriptToolbox/releases).
2.  **Run the Installer:** Run the `--FSTB-Installation.bat` script. This will create a `FSTB-CreateSubtitles` folder containing the necessary configuration files and batch scripts.
3.  **Install Subtitle Edit:** This tool relies on [Subtitle Edit](https://www.nikse.dk/subtitleedit) and its integration with the Purfview-Whisper transcription engine. Please install it if you haven't already.

### Step 2: Configure Purfview-Whisper

To ensure FunscriptToolbox can perform local transcriptions, you need to tell it where to find the Purfview-Whisper engine, which is managed through Subtitle Edit.

1.  **Open Subtitle Edit** and navigate to **Video -> Audio to text (Whisper)...**
2.  **Configure the Engine:**
    *   **(1)** Set the **Engine** to `Purfview's Faster-Whisper`. If it's not installed, Subtitle Edit will prompt you to download it.
    *   **(2)** Click the `...` button to open the model downloader.
    *   **(3)** From the dropdown, select the `* large-v2` model.
    *   **(4)** Click **Download**. This ensures the model is available for both Subtitle Edit and FunscriptToolbox.
    <img width="733" height="371" alt="image" src="https://github.com/user-attachments/assets/eb01c50a-4902-4a58-b94c-ac5606f898ef" />

3.  **Find the Whisper Path:** The Purfview-Whisper application is now installed in one of these locations:
    *   If you used the **portable** version of Subtitle Edit: `[Path_To_Subtitle_Edit]\Whisper\Purfview-Whisper-Faster`
    *   If you used the **installer**: `%APPDATA%\Subtitle Edit\Whisper\Purfview-Whisper-Faster`
4.  **Update the Config File:**
    *   Open the `--FSTB-SubtitleGeneratorConfig.json` file located in the `FSTB-CreateSubtitles` folder.
    *   Find the `ApplicationFullPath` property.
    *   Replace `[TOREPLACE-WITH-PathToPurfview]` with the full path to the `Purfview-Whisper-Faster` directory you located above. Remember to use double backslashes (`\\`) in the path.

    **Example:**
    `"ApplicationFullPath": "C:\\Users\\YourName\\AppData\\Roaming\\Subtitle Edit\\Whisper\\Purfview-Whisper-Faster\\faster-whisper-xxl.exe",`

### Step 3: Configure AI API Keys

The tool requires API keys to communicate with AI services for advanced processing.

1.  **Generate the Private Config File:**
    *   Run the `--FSTB-CreateSubtitles.bat` script once (even if there is nothing in the folder). The process will likely stop and show you some "To-Do" tasks. This is expected.
    *   This initial run will create a new file named `--FSTB-SubtitleGeneratorConfig.private.config` in the same folder.
2.  **Add Your API Keys:**
    *   You will need keys from the following services. The default configuration relies on them, and both offer free tiers that are sufficient for getting started.
        *   **Gemini (Google AI):** [Get your key here](https://aistudio.google.com/app/apikey)
        *   **Poe.com:** [Get your key here](https://poe.com/api_keys)
    *   Open the `--FSTB-SubtitleGeneratorConfig.private.config` file in a text editor.
    *   Paste your API keys into the corresponding `null` fields.

    **Before:**
    ```json
    {
      "APIGeminiAI": null,
      "APIKeyPoe": null
    }
    ```
    **After:**
    ```json
    {
      "APIGeminiAI": "AIzaSy...your...gemini...key...",
      "APIKeyPoe": "your-poe-key-goes-here-12345"
    }
    ```
3.  **Save the file.** Your setup is now complete!

---

## Workflows

Now that you're set up, you are ready to start creating subtitles. The recommended process depends on your quality goals.

*   **[[High-Quality Subtitle Workflow]]**
    *   This is the recommended, multi-stage process for achieving the best possible results. It involves iterative steps of automated processing and manual refinement.

---

## Configuration Deep Dive

The default configuration is a great starting point, but you can customize every aspect of the pipeline to suit your needs. The links below will take you to detailed documentation for each major component of the configuration file.

*   **[[Configuration: Audio Extractors]]**
*   **[[Configuration: Transcribers]]**
*   **[[Configuration: Translators]]**
*   **[[Configuration: Outputs]]**
*   **[[Configuration: Metadata Aggregation]]**
*   **[[Configuration: The AI Process (AIEngine & AIOptions)]]**