Here is a general documentation for the different object types, along with brief descriptions of their parameters:

### SubtitleForcedTimingsParser
   - Description: Defines patterns for parsing special tags in the "Forced Timings" subtitle file.
   - Parameters:
     - `FileSuffix`: Suffixe for the file to read.
     - `PatternNoVoice`: Pattern for identifying sections with no voice.
     - `PatternContext`: Pattern for extracting context information.
     - `PatternScreengrab`: Pattern for extracting screengrab information.
     - `PatternTalker`: Pattern for extracting talker information.
     - `PatternAudioNormalization`: Pattern for extracting audio normalization information.

### AudioExtractor
   - Description: Configures the audio extraction process.
   - Parameters:
     - `DefaultFfmpegWavParameters`: Default FFmpeg parameters for extracting WAV audio. This setting is used only if the "Forced Timings" file does not include any `Audio Normalization` settings.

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

The `SharedObjects` section allows for modular and reusable configuration by defining objects that can be referenced multiple times. This helps in maintaining consistency and reducing duplication in the configuration.

### Transcribers

Common parameters for all transcribers:
  - `Enabled` _(default: true)_: Flag to enable/disable the transcriber.
  - `TranscriptionId` **(required)**: Unique identifier for the transcription.
  - `Language` _(default: null)_: Language of the audio (null for auto-detection).
  - `TranscriberTool` **(required)**: Transcriber tool configuration (see below).
  - `Translators`: Array of translator configurations to use on this specific transcription (see below for the different types).

#### WhisperFullAudio
- Description: Configures Whisper-based transcriber for full audio transcription.

#### WhisperMergedVADAudio
- Description: Configures Whisper-based transcriber for merged Voice Activity Detection (VAD) audio segments.
- Additional Parameters:
  - `SilenceGapDuration` _(default: 0.3)_: Duration for the silence gap between merged audio segments.

#### WhisperSingleVADAudio
- Description: Configures Whisper-based transcriber for single Voice Activity Detection (VAD) audio segments.
- Additional Parameters:
  - `ExpandStart` _(default: 0.0)_: Duration to expand the audio segment at the start.
  - `ExpandEnd` _(default: 0.0)_: Duration to expand the audio segment at the end.

#### Object referenced by transcribers

##### TranscriberTool: PurfviewWhisper
   - Description: Configures the Purfview Whisper transcription tool.
   - Parameters:
     - `ApplicationFullPath` **(required)**: Path to the Purfview Whisper executable.
     - `AdditionalParameters` _(default: "")_: Additional command-line parameters for Purfview Whisper.
     - `Model` **(required)**: The Whisper model to use for transcription (ex. Large-V2).
     - `ForceSplitOnComma` _(default: true)_: Flag to force splitting on commas. Sometimes, Whisper might return subtitles with long sentences containing commas. When enabled, this feature will break the sentence into multiple subtitles.
     - `RedoBlockLargerThen` _(default: true)_: Threshold for redoing transcription blocks larger than the specified duration. Sometimes, Whisper has trouble transcribing a part and will create long subtitles duration (ex. > 30 seconds). When enabled, this will redo a transcription of that section. Usually, the second pass will create shorter subtitles.

### Translators

Common parameters for all translators:
  - `Enabled` _(default: true)_: Flag to enable/disable the translator.
  - `TranslationId` **(required)**: Unique identifier for the translation.
  - `TargetLanguage` _(default: English)_: Target language for translation.

#### GoogleV1API
- Description: Configures the Google V1 API for translation.

#### DeepLWithFiles
- Description: Configures the DeepL translator using files.
- Additional Parameters:
  - `MaximumCharactersPerFile` _(default: 1300)_: Maximum number of characters per file for translation.

#### DeepLAPI
- Description: Configures the DeepL translator using API.
- Additional Parameters:
  - `BaseAddress` _(default: https://api-free.deepl.com)_: Base address of the DeepL API.
  - `APIKeyName` _(default: APIKeyDeepL)_: Name of the API key for authentication. This is the name of the key to read in the '.private.json' file.
  - `Formalilty` _(default: prefer_less)_: Formality level for the translation (only used some language, see [DeepL documentation](https://developers.deepl.com/docs/api-reference/translate/openapi-spec-for-text-translation) for more information).
  - `NbPerRequest` _(default: 50)_: Number of translations per request.

#### AIChatBot
- Description: Configures an AI-based chat bot translator. 
- Additional Parameters:
  - `MessagesHandler`: Configuration for handling messages in the chat bot (see below for the different types).

This translator will produce files with prompt that needs to be given to an AI.  
For each file, the user will need to (ideally, in order):
- Copy the prompt from the file and paste it into the chat for an AI.
- Wait the the AI response.
- Copy the AI response and paste it over the old content of the file (i.e. replace the content of the file with only the response). 
On the next execution of the tool, the file will be parsed to get the AI translation, and then soft-deleted (i.e. moved to the debug folder).

#### AIGenericAPI
- Description: Configures a generic AI-based translator using an API.
- Additional Parameters:
  - `BaseAddress` **(required)**: Base address of the AI translator API.
  - `Model` _(default: null)_: Model to use for translation.
  - `ValidateModelNameInResponse` _(default: false)_: Flag to validate the model name in the API response. Useful for LMStudio to make sure that the server is using the right model.
  - `APIKeyName` _(default: null)_: Name of the API key for authentication. This is the name of the key to read in the '.private.json' file.
  - `TimeOut` _(default: 5:00)_: Timeout duration for the API requests.
  - `RequestBodyExtension` _(default: null)_: Additional parameters to include in the request body. See the API documentation to see which parameters can be used.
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
  - `DebugNbRequestsLimit` _(default: null)_: Limit on the number of requests for debugging purposes. For example, you might set the value to 1 and then validate the request/response in the log folder until you are satisfied with the AI response.
  - `MessagesHandler`: Configuration for handling messages in the AI translator (see below for the different types).

This translator will produce files only if the response cannot be automatically parsed.  
When that happen, the user will need to open the files and manually fix the mistakes (ex. json formatting).  
On the next execution of the tool, the file will be parsed to get the AI translation, and then soft-deleted if the format is valid.

#### Object referenced by translators

##### AIPrompt

   - Description: Defines prompts for AI-based translation.
   - Parameters:
     - `Lines`: An array of strings representing the lines of the prompt.

##### AIMessagesHandler (base)
   - Description: These classes handle the creation of requests and handling of responses for the AI-based translation services.
   - Parameters:
     - `SystemPrompt` (default: null): The system prompt for the AI service.
     - `FirstUserPrompt` (default: null): The prompt for the first user message (or all messages if OtherUserPrompt is null).
     - `OtherUserPrompt` (default: null): The prompt for other user messages.

##### AIMessagesHandler Multishot (AIMessagesHandlerMultishot.cs)
Inherits from AIMessagesHandler.

MaxPreviousShot (optional, default: 20): The maximum number of previous shots to include in the AI request.
IncludeExamples (optional, default: true): Specifies whether to include translation examples in the AI request.
IncludeContext (optional, default: true): Specifies whether to include context in the AI request.
IncludeTalker (optional, default: true): Specifies whether to include the talker in the AI request.
ContextTextFormat (optional, default: "Context{{<text>}}"): The format string for context text.
TalkerTextFormat (optional, default: "Talker{{<text>}}"): The format string for talker text.
OriginalTextFormat (optional, default: "Original{{<text>}}"): The format string for original text.
TranslationTextFormat (optional, default: "Translation{{<text>}}"): The format string for translated text.
TranslationTextExtractionRegex (optional, default: "{+(?<text>[^}]*)"): The regular expression pattern for extracting translated text from the AI response.

### Subtitle Outputs

#### SubtitleOutput (base)
- Description: Base class for all subtitle outputs.
- Parameters:
  - `Enabled`: Flag to enable/disable the output.
  - `FileSuffixe`: Suffix to append to the output file name.

#### SingleTranslationSrt
- Description: Configures subtitle output with a single translation.
- Additional Parameters:
  - `TranscriptionId`: Identifier of the transcription to use.
  - `TranslationId`: Identifier of the translation to use.

#### MultiTranslationSrt
- Description: Configures subtitle output with multiple translations.
- Additional Parameters:
  - `TranscriptionId`: Identifier of the transcription to use.
  - `TranslationOrder`: Order of translations to include in the output.

#### WIPSrt
- Description: Configures Work In Progress (WIP) subtitle output.
- Additional Parameters:
  - `TranscriptionOrder`: Order of transcriptions to include in the output.
  - `TranslationOrder`: Order of translations to include in the output.
