Here is a general documentation for the different object types, along with brief descriptions of their parameters:

### SubtitleForcedTimingsParser
   - Description: Defines patterns for parsing special tags in the "Forced Timings" subtitle file (also known as '.perfect-vad.srt').
   - Parameters:
     - `FileSuffix`: Suffixe for the file to read.
     - `PatternNoVoice`: Pattern for identifying sections with no voice.   
        NoVoice is rarely needed.  
        This is for a case where someone wants to add a 'context' where no one is talking (i.e. only context subtitles).  
        Adding NoVoice will remove that part from MergedVad/SingleVad transcriptions.
        Example: ```{NoVoice}```
     - `PatternContext`: Pattern for extracting context information.  
        Set the context for the next part of the scene.  
        This will be included in the prompt given to an AI.  
        Example: ```{Context:The scene takes place in a bar. A woman accosted the POV-Man and will talk to him, then...}```
     - `PatternScreengrab`: Pattern for extracting screengrab information.  
        Allow to create a subtitle for something written on the screen.  
        The tool **will not** do OCR.  
        I suggest using one of the AI models supporting images and do OCR/translation and then adding a subtitle.
        Example: ```{Screengrab:<translated text>}```
     - `PatternTalker`: Pattern for extracting talker information.  
        Allow to specify who's talking. It can also be used to add context only for that subtitle.
        Optional. It might help the AI make a better translation if multiple people are talking (ex. MaleA, MaleB, WomanA).
        Example: ```{Talker:Woman, while removing her bra}```
     - `PatternAudioNormalization`: Pattern for extracting audio normalization information.  
        Allow to specify which ffmpeg setting to use for the audio normalization of that part of the scene (until the next setting or the end of the file).  
        Example: ```{NormAudio:-af "loudnorm=I=-16:TP=-1"}```

### AudioExtractor
   - Description: Configures the audio extraction process.
   - Parameters:
     - `DefaultFfmpegWavParameters`: Default FFmpeg parameters for extracting WAV audio.  
       This setting is used only if the "Forced Timings" file does not include any `Audio Normalization` settings.

### SharedObjects
   - Description: This does not do anything by itself. It's only a place to define reusable objects that can be referenced multiple times in the configuration.
   - Usage: Objects in `SharedObjects` are assigned a unique identifier using the `"$id"` property. They can be referenced in other parts of the configuration using the `"$ref"` property followed by the object's identifier.
   - Example:
     ```json
     {
       "$id": "TranslatorGoogleV1",
       "$type": "GoogleV1API",
       "Enabled": true,
       "TranslationId": "google",
       "TargetLanguage": "English"
     }
     ```
     This object can be referenced using `{ "$ref": "TranslatorGoogleV1" }` in other parts of the configuration.

The `SharedObjects` section allows for modular and reusable configuration by defining objects that can be referenced multiple times. This helps maintain consistency and reduce duplication in the configuration.

### Transcribers

Common parameters for all transcribers:
  - `Enabled` _(default: true)_: Flag to enable/disable the transcriber.
  - `TranscriptionId` **(required)**: Unique identifier for the transcription.
  - `Language` _(default: null)_: Language of the audio (null for auto-detection).
  - `TranscriberTool` **(required)**: Transcriber tool configuration (see below).
  - `Translators`: Array of translator configurations for this specific transcription (see below for the different types).

#### FullAudio
- Description: Transcriber for full audio transcription. In this case, the full audio is given to the TranscriberTool for transcription.

#### MergedVADAudio
- Description: Transcriber for merged Voice Activity Detection (VAD) audio segments. In this case, a single audio file is transcribed, containing only the audio segments where someone is talking, separated by silence gaps.
- Additional Parameters:
  - `SilentGapDuration` _(default: 0.3)_: Duration for the silence gap between audio segments.
  - `UseTimingsFromId` _(default: null)_: By default, the merged vad is created from the timing found in the "Forced Timings" subtitle file (also known as '.perfect-vad.srt'). With this parameter, it's possible to use the timings for another transcription.

#### SingleVADAudio
- Description: Transcriber for single Voice Activity Detection (VAD) audio segments. In this case, every audio segment, where someone is talking, is transcribed individually.
- Additional Parameters:
  - `ExpandStart` _(default: 0.0)_: Duration to expand the audio segment at the start.
  - `ExpandEnd` _(default: 0.0)_: Duration to expand the audio segment at the end.
  - `UseTimingsFromId` _(default: null)_: By default, the merged vad is created from the timing found in the "Forced Timings" subtitle file (also known as '.perfect-vad.srt'). With this parameter, it's possible to use the timings for another transcription.

#### Object referenced by transcribers

##### TranscriberTool: PurfviewWhisper
   - Description: Configures the Purfview Whisper transcription tool.
   - Parameters:
     - `ApplicationFullPath` **(required)**: Path to the Purfview Whisper executable.
     - `AdditionalParameters` _(default: "")_: Additional command-line parameters for Purfview Whisper.
     - `Model` **(required)**: The Whisper model to use for transcription (ex. Large-V2).
     - `ForceSplitOnComma` _(default: true)_: Flag to force splitting on commas.  
       Sometimes, Whisper might return subtitles with really long sentences containing commas.  
       When enabled, this feature will break the sentence into multiple subtitles.
     - `RedoBlockLargerThen` _(default: true)_: Threshold for redoing transcription blocks larger than the specified duration.  
       Sometimes, Whisper has trouble transcribing a part and will create long subtitles duration (ex. > 30 seconds). 
       When enabled, this will redo a transcription of that section. Usually, the second pass will create shorter subtitles.
     - `IgnoreSubtitleShorterThen` _(default: 0.020)_: Threshold mostly to remove subtitle with a duration a 0.00s that are sometime created by whisper.

##### TranscriberTool: ExternalSrt
   - Description: Configures an external transcription tool.  
     This can be used to import an existing subtitle file into the process, or to transcribe using an external tool like "CapCut".
   - Parameters:
      - `OverrideFileSuffixe` _(default: null)_: By default, the translator tool will expect you to create a file like `<filename>.TODO-import-00001.srt` and then delete the file when it's provided. With this parameter, and only when there is a single audio to transcribe, you can change the file name to `<filename><OverrideFileSuffixe>` (ex. "SIVR-1245.srt"). In that case, the .srt file will not be deleted. 
   - Manual Process:  
     This translator tool will produce .wav file for all the audio that needs to be transcribed (usually only one).  
     The user has to create a file with the same name with the extension `.srt` instead of `wav`.  
     For example, `PRVR-039-A.TODO-import-00001.wav` => `PRVR-039-A.TODO-import-00001.srt`  

### Translators

Common parameters for all translators:
  - `Enabled` _(default: true)_: Flag to enable/disable the translator.
  - `TranslationId` **(required)**: Unique identifier for the translation.
  - `TargetLanguage` _(default: English)_: Target language for translation.

#### GoogleV1API
- Description: Call Google V1 API for translation.

#### DeepLWithFiles
- Description: Use DeepL for translation, using files as intermediate.
- Additional Parameters:
  - `MaximumCharactersPerFile` _(default: 1300)_: Maximum number of characters per file for translation.
- Manual Process:
  This translator will produce files containing only the text to translate.  
  For each file, the user will need to:
  - Copy the whole file content into DeepL Windows App (or web page).
  - Wait for the translation.
  - Copy the translation and paste it over the old file content (i.e., replace the file's content with only the response).
  On the next execution of the tool, the files will be parsed to extract the translation, and then soft-deleted (i.e. moved to the debug folder).

#### DeepLAPI
- Description: Call DeepL API for translation.
- Additional Parameters:
  - `BaseAddress` _(default: https://api-free.deepl.com)_: Base address of the DeepL API.
  - `APIKeyName` _(default: APIKeyDeepL)_: Name of the API key for authentication.  
     This is the name of the key to read in the '.private.json' file.
  - `Formalilty` _(default: prefer_less)_: Formality level for the translation (only used for a few languages, see [DeepL documentation](https://developers.deepl.com/docs/api-reference/translate/openapi-spec-for-text-translation) for more information).
  - `NbPerRequest` _(default: 50)_: Number of translations per request.

#### AIChatBot
- Description: Use AI-based chatbot for translation, using files as intermediate.   
- Additional Parameters:
  - `MessagesHandler`: Configuration for handling messages in the chatbot (see below for the different types).
- Manual Process:  
  This translator will produce files containing the prompt to feed an AI.  
  For each file, the user will need to (ideally, in order):
  - Copy the prompt from the file and paste it into the chat for an AI.
  - Wait for the AI response.
  - Copy the AI response and paste it over the old content of the file (i.e., replace the file's content with only the response). 
  On the next tool execution, the files will be parsed to extract the AI translation and then soft-deleted (i.e., moved to the debug folder).

#### AIGenericAPI
- Description: Call a generic AI-based API for translation (mistral, openAI, local LM Studio, etc).
- Additional Parameters:
  - `BaseAddress` **(required)**: Base address of the AI translator API.
  - `Model` _(default: null)_: Model to use for translation.
  - `ValidateModelNameInResponse` _(default: false)_: Flag to validate the model name in the API response.  
     This is useful for LMStudio to ensure the server uses the right model.
  - `APIKeyName` _(default: null)_: Name of the API key for authentication.  
    This is the name of the key to read in the '.private.json' file.
  - `TimeOut` _(default: 5:00)_: Timeout duration for the API requests.
  - `RequestBodyExtension` _(default: null)_: Additional parameters to include in the request body.  
Check the documentation for the API (ex. OpenAI, mistral, claude, etc) to see which parameters can be used in the request body.
    - Example:
    ```json
    "RequestBodyExtension": {
            "max_tokens": 40,
            "temperature": 0.7,
            "response_format": {
              "type": "json_object"
            }
          }
     ```
  - `DebugNbRequestsLimit` _(default: null)_: Limit on the number of requests for debugging purposes.  
    For example, you might set the value to 1 and then validate the request/response in the log folder until you are satisfied with the AI response.
  - `MessagesHandler`: Configuration for handling messages in the AI translator (see below for the different types).
- Manual Process:  
  This translator will produce files only if the API response cannot be automatically parsed.  
  Even though the tool can automatically fix some error types in the response (ex. missing comma), some errors might remain.
  For each file, the user needs to fix the mistake or delete the files, in which case, the request will be resent to the API.  
  On the next tool execution, the files will be parsed to extract the AI translation, and then soft-deleted (i.e. moved to the debug folder).

#### Object referenced by translators

##### AIPrompt

   - Description: Defines prompts for AI-based translation.  
     The tool will replace the strings "[TranscriptionLanguage]" and "[TranslationLanguage]" with the right information (ex. Japanese and English). 
   - Parameters:
     - `Lines`: An array of strings representing the lines of the prompt.

##### AIMessagesHandler (base)
   - Description: These classes handle the creation of requests and handling of responses for the AI-based translation services.
   - Parameters:
     - `SystemPrompt` _(default: null)_: The system prompt for the AI service.
     - `FirstUserPrompt` _(default: null)_: The prompt for the first user message (or all messages if OtherUserPrompt is null).
     - `OtherUserPrompt` _(default: null)_: The prompt for other user messages (use an empty string if you only want to send a user prompt on the first request).

##### AIMessagesHandler: Json

   - Description: This handler will send requests, formatted as JSON, that contain multiple texts to translate into a single request.  
     For example, a request might look like this:  
     ```json  
     [
       {
         "Context": "The whole scene takes place in a bedroom with a bunk bed. In this first part, the POV-man is alone in the room, in the lower bed and he's getting a phone call.",
         "Talker": "HisBrother, on the phone",
         "StartTime": "28.4",
         "Original": "お兄ちゃん、"
       },
       {
         "Talker": "HisBrother",
         "StartTime": "30.3",
         "Original": "今から帰るんだけど、"
       },
      {
         "Talker": "HisBrother",
         "StartTime": "31.7",
         "Original": "ちょっと起きてて下さい。"
       },
       ...
     ]
     ```
   - Parameters:
     - `MaxItemsInRequest` _(default:  20)_: The maximum number of items to include in a single AI request.
     - `OverlapItemsInRequest` _(default: 0)_: The number of items to overlap between consecutive AI requests.
     - `IncludeStartTime` _(default: true)_: Specifies whether to include or not the start time in the AI request.
     - `IncludeContext` _(default: true)_: Specifies whether to include or not the context in the AI request (as defined in the Forced Timings file).
     - `IncludeTalker` _(default: true)_: Specifies whether to include or not the talker in the AI request (as defined in the Forced Timings file).
     - `IncludeParts` _(default: false)_: Specifies whether to include or not Parts in the AI request when a transcribed Text overlaps multiple timings (from the Forced Timings file).
     - `PreviousTranslationId` _(default: null)_: Specifies the Id of another translation. The request will then also contain a field "PreviousTranslation". `FirstUserPrompt` should be used to give instructions to the AI.  
       For example:  
       ```json 
       "FirstUserPrompt": {
              "Lines": [
		  "I would like you to refine the translations.",
		  "Make sure that the translation feels natural and sounds like something someone would really say in the current context of the scene.",
		  "And if they say basically the same thing multiple times (ex. are you about to cum, you came, look at how much you came, it's so good), try to find an interesting way to say it.",
		  "Don't expand. Your new translation length should still be inline with the original text, just more natural sounding."
              ]
            },
     ```

##### AIMessagesHandler: Multishot  (only useful for AIGenericAPI translator)

   - Description: This handler will send requests that contain previous prompts & responses before the real prompt.  
     Only one text will be translated for each request.  
     This is useful for less sophisticated AI to force them to follow a specific pattern.  
     For example, a request might contain the following messages:  
     ```  
     system: <system prompt>
     user: Original{{これは動画の一部ではありません。}}
     assistant: Translation{{This is not part of the video,}}
     user: Original{{これはただの例です...}}
     assistant: Translation{{it's only an example...}}
     user: Original{{あなたが理解していることを確認するために、}}
     assistant: Translation{{to make sure that you understand,}}
     user: Original{{私があなたに従ってほしい形式です。}}
     assistant: Translation{{the format that I want you to follow.}}
     user: Original{{次に提供するテキストは、動画の最初のものです。}}
     assistant: Translation{{The text I'll provide next is the first one from the video.}}
     user: Original{{私と寝たい？}}
     ```
   - Parameters:
     - `MaxPreviousShot` _(default: 20)_: The maximum number of previous shots to include in the AI request.
     - `IncludeExamples` _(default: true)_: If there is less the MaxPreviousShot available, specify whether to include or not the translation examples in the request (i.e. the first five prompts & responses in the example above).
     - `IncludeContext` _(default: true)_: Specifies whether to include or not the context in the AI request (as defined in the Forced Timings file).
     - `IncludeTalker` _(default: true)_: Specifies whether to include or not the talker in the AI request (as defined in the Forced Timings file).
     - `ContextTextFormat` _(default: "Context{{\<text\>}}")_: The format string for how the context text will be included in the prompt.
     - `TalkerTextFormat` _(default: "Talker{{\<text\>}}")_: The format string for how the talker text will be included in the prompt.
     - `OriginalTextFormat` _(default: "Original{{\<text\>}}")_: The format string for how the original text will be included in the prompt.
     - `TranslationTextFormat` _(default: "Translation{{\<text\>}}")_: The format string for how the translation text will be included in the prompt.
     - `TranslationTextExtractionRegex` _(default: "{+(?\<text\>[^}]*)")_: The regular expression pattern for extracting translated text from the AI response.

### Subtitle Outputs

Common parameters for all outputs:
  - `Enabled` _(default: true)_: Flag to enable/disable the translator.
  - `FileSuffix` **(required)**: Suffix to append to the output file name.
  - `SubtitlesToInject` _(default: null)_: Subtitles to inject in the final output. Origin can be `Start` or `End`.  
    Example:  
    ```json
      "SubtitlesToInject": [
        {
          "Origin": "Start",
          "OffsetTime": "00:00:05",
          "Duration": "00:00:10",
          "Lines": [
            "Created using the FunscriptToolbox and SubtitleEdit.",
            "The initial transcription was generated with Whisper, and the translation was provided by the Claude-3-Opus model.",
            "Both the transcription and translation underwent manual review and adjustment to improve their accuracy and quality."
          ]
        }
      ]
    ```
#### CostReport
- Description: Write the 'cost' of transcription and translation to the console and/or to a text file.
- Additional Parameters:
  - `OutputToConsole` _(default: true)_: Flag to write, or not, to the console.
  - `IsGlobalTranscriptionReport` _(default: true)_: If true, create a single item for all the transcriptions. If false, create an item for each transcription.
  - `IsGlobalTranslationReport` _(default: false)_: If true, create a single item for all the translations. If false, create an item for each translation.

#### SubtitleOutputWav 
- Description: Write a wav file.
- Additional Parameters:
  - `FfmpegWavParameters` _(default: null)_: FFmpeg parameters to use for the wav file. For example:  
  ```"FfmpegWavParameters": "-af \"highpass=f=1000,loudnorm=I=-16:TP=-1\""```

#### SingleTranslationSrt
- Description: Generate a subtitle file with a single translation for a specific transcription.
- Additional Parameters:
  - `TranscriptionId` **(required)**: Identifier of the transcription to use.
  - `TranslationId` **(required)**: Identifier of the translation to use.

#### MultiTranslationSrt
- Description: Generate a subtitle file with multiple translations for a specific transcription.
- Additional Parameters:
  - `TranscriptionId` **(required)**: Identifier of the transcription to use.
  - `TranslationsOrder` **(required)**: Order of translations to include in the output.  
    If the last item is '*', all the unlisted translations will be included at the end.

#### WIPSrt
- Description: Configures Work In Progress (WIP) subtitle output.
- Additional Parameters:
  - `TranscriptionsOrder` **(required)**: Order of transcriptions to include in the output.  
    If the last item is '*', all the unlisted transcription will be included at the end.
  - `TranslationsOrder` **(required)**: Order of translations to include in the output.  
    If the last item is '*', all the unlisted translations will be included at the end.
  - `IncludeExtraTranscriptions` _(default: true)_: Include or not the extra transcriptions (eg. transcriptions don't overlap a forced timings subtitles).
  - `MinimumOverlapPercentage` _(default: 10)_: If a transcription overlaps more than one "forced timing", only consider overlaps greater than this percentage.
  - `MinimumSubtitleDuration` _(default: 1.5s)_: Expand subtitle duration if they are less than this value.
  - `MinimumSubtitleDuration` _(default: 0.5s)_: Expand subtitle duration by this value.
  - `AutoSelectSingleChoice` _(default: false)_: If only a single translation is available for a given subtitle, set the text to only that translation.

#### TrainingData
- Description: Configures Training data JSON output. The idea for this output is to import the final .srt file, redo the transcription for the timings from that file, and produce a single JSON file that contains the original text and the translation/final human adjustments. Those files could be used to train an AI. 
- Additional Parameters:
  - `SrtSuffix` **(required)**: File suffix for the final `.srt` file. This file will be reloaded on every execution. So it's possible to refresh the training data after changing some text in the file.
  - `MergedVadId` **(required)**: Id of the merged vad transcription.

