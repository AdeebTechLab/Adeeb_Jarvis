# Jarvis AI Assistant

Jarvis is a desktop voice assistant built with Python and PyQt5. It listens for voice commands, understands the type of request, performs local or web tasks, answers general questions, searches the internet for real-time information, generates images, and shows conversations through a graphical interface.

The project is primarily written for Windows, although some automation code has macOS-specific commands.

## Features

### Voice interaction
- Starts speech recognition from the microphone button in the GUI.
- Uses Selenium and a local HTML page with browser speech recognition.
- Supports language selection through `InputLanguage`.
- Automatically translates non-English recognized speech to English.
- Converts assistant responses to speech using Microsoft Edge TTS voices.
- Plays generated speech with Pygame.

### Artificial intelligence
- Uses Cohere to classify each command into a general query, real-time query, application task, or system task.
- Uses Groq for general chat and content generation.
- Uses DuckDuckGo to collect real-time web search results.
- Keeps chat history in `Data/ChatLog.json`.
- Includes retry handling and chat-log reset for chatbot API errors.
- Supports custom predefined replies for selected questions.

### Desktop automation
- Opens applications or fallback websites.
- Closes desktop applications.
- Plays YouTube searches.
- Searches topics on Google.
- Searches topics on YouTube.
- Controls system volume: mute, unmute, volume up, and volume down.
- Writes AI-generated content to a text file and opens it.
- Executes multiple supported commands in one request.

### Image generation
- Detects image-generation requests.
- Sends prompts to the Hugging Face Stable Diffusion XL API.
- Generates four image variants.
- Saves images inside the `Data` folder.
- Opens generated images automatically.

### PyQt5 graphical interface
- Frameless full-screen desktop window.
- Animated Jarvis display.
- Home and chat views.
- Microphone on/off control.
- Live assistant status.
- Persistent conversation display.
- Minimize, maximize, restore, and close controls.
- Window dragging from the custom top bar.

## Project structure

```text
Jarvis-main/
|-- Main.py                      # Application entry point and request routing
|-- README.md                   # Project documentation
|-- Requirements.txt            # Python dependencies
|-- CHANGES.md                  # Previous modification history
|-- .env                        # Local secrets and assistant configuration
|-- Backend/
|   |-- Model.py                # Cohere decision-making model
|   |-- Chatbot.py             # Groq conversational chatbot
|   |-- RealtimeSearchEngine.py # Web search and real-time answers
|   |-- Automation.py          # Browser, application, content, and system tasks
|   |-- SpeechToText.py        # Microphone and speech recognition
|   |-- TextToSpeech.py        # Text-to-speech playback
|   `-- ImageGeneration.py     # Hugging Face image generation
|-- Frontend/
|   |-- GUI.py                 # PyQt5 graphical interface
|   |-- Files/                 # Runtime status and chat data
|   `-- Graphics/              # GUI icons and animation
|-- Data/
|   |-- ChatLog.json           # Persistent chat history
|   |-- Voice.html             # Browser speech-recognition page
|   `-- Generated files        # Speech and image output
`-- code/                      # Reference screenshots and project material
```

## Requirements

- Windows 10 or Windows 11
- Python 3.12 is recommended
- Google Chrome
- Internet connection
- Microphone and browser permission for speech recognition
- Speakers for text-to-speech
- Valid API keys for the features you want to use

## Python dependencies

The main dependencies are listed in `Requirements.txt`:

- `python-dotenv`
- `groq`
- `beautifulsoup4` / `bs4`
- `pillow`
- `rich`
- `requests`
- `cohere`
- `ddgs`
- `selenium`
- `mtranslate`
- `pygame`
- `edge-tts`
- `PyQt5`
- `webdriver-manager`

## Installation

Open PowerShell in the project directory and run:

```powershell
cd C:\Users\Adeeb\Downloads\Jarvis-main
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r Requirements.txt
```

If a virtual environment is not required, install dependencies directly:

```powershell
py -3.12 -m pip install -r Requirements.txt
```

Python 3.15 is not recommended because it may not provide compatible wheels for older packages such as Pygame.

## Environment configuration

Create or update `.env` in the project root:

```dotenv
Username=User
Assistantname=Jarvis
CohereAPIKey=your_cohere_api_key
GroqAPIKey=your_groq_api_key
HuggingFaceAPIKey=your_hugging_face_api_key
AssistantVoice=en-US-AriaNeural
InputLanguage=en-US
```

### Configuration variables

| Variable | Purpose |
|---|---|
| `Username` | Name displayed for the user in chat |
| `Assistantname` | Name used for the assistant |
| `CohereAPIKey` | Cohere API key used for query classification |
| `GroqAPIKey` | Groq API key used for chat and content |
| `HuggingFaceAPIKey` | Hugging Face API key used for image generation |
| `AssistantVoice` | Edge TTS voice, for example `en-US-AriaNeural` |
| `InputLanguage` | Speech-recognition language, for example `en-US` |

Never commit real API keys to Git or share `.env` publicly.

## Running Jarvis

Run the application with Python 3.12:

```powershell
py -3.12 Main.py
```

To keep startup logs visible:

```powershell
py -3.12 -u Main.py
```

The GUI starts a background listener thread. When the microphone button is activated, Jarvis listens continuously until it detects speech and then processes the command.

## Example commands

### Conversation
- `What is Python programming?`
- `Explain machine learning`
- `How can I study more effectively?`
- `Tell me a joke`

### Real-time information
- `What is today's headline?`
- `What is the latest news about Apple?`
- `Who is the current president?`
- `What is the weather today?`

### Applications
- `Open Chrome`
- `Open Notepad`
- `Close Chrome`
- `Open Facebook`

### Browser searches
- `Google search artificial intelligence`
- `YouTube search Lo-fi music`
- `Play Afsanay`

### Content generation
- `Write an application for a sick leave`
- `Write an article about renewable energy`

### System controls
- `Mute`
- `Unmute`
- `Volume up`
- `Volume down`

### Image generation
- `Generate image of a futuristic city`
- `Generate image of a lion on a mountain`

### Exit
- `Bye Jarvis`
- `Exit`

Jarvis can also process multiple commands together, such as:

```text
Open Chrome and tell me about Mahatma Gandhi
```

## How it works

1. The GUI initializes chat and microphone state files.
2. The first thread waits for the microphone status to become active.
3. `SpeechRecognition()` listens and converts voice to text.
4. `FirstLayerDMM()` sends the text to Cohere for classification.
5. The main application routes the result:
   - General questions go to Groq chat.
   - Real-time questions use DuckDuckGo and Groq.
   - Automation commands run through `Backend/Automation.py`.
   - Image requests start `Backend/ImageGeneration.py`.
   - Exit commands end the session.
6. The answer is displayed in the GUI and spoken through Edge TTS.

## Runtime files

| File | Purpose |
|---|---|
| `Frontend/Files/Mic.data` | Microphone enabled/disabled state |
| `Frontend/Files/Status.data` | Current assistant status |
| `Frontend/Files/Responses.data` | Last text displayed in the GUI |
| `Frontend/Files/Database.data` | Formatted chat history |
| `Frontend/Files/ImageGeneration.data` | Image-generation request state |
| `Data/ChatLog.json` | Saved conversation |
| `Data/speech.mp3` | Latest generated speech |

## Individual module testing

The backend modules can be tested separately:

```powershell
py -3.12 Backend\Model.py
py -3.12 Backend\Chatbot.py
py -3.12 Backend\RealtimeSearchEngine.py
py -3.12 Backend\SpeechToText.py
py -3.12 Backend\TextToSpeech.py
py -3.12 Backend\ImageGeneration.py
py -3.12 Frontend\GUI.py
```

## Troubleshooting

### `PyQt5` crashes or cannot create a window

Use Python 3.12 and install a compatible PyQt5 build:

```powershell
py -3.12 -m pip uninstall -y PyQt5 PyQt5-Qt5 PyQt5-sip
py -3.12 -m pip install --no-cache-dir PyQt5==5.15.11 PyQt5-Qt5==5.15.2 PyQt5-sip==12.15.0
```

### `Pygame` fails to install

Do not use Python 3.15 for this project. Install and use Python 3.12.

### API key errors

Make sure `.env` exists in the project root and contains valid API keys:

- Cohere for query classification
- Groq for general answers
- Hugging Face for image generation

### Chrome or speech recognition does not start

- Confirm Google Chrome is installed.
- Allow microphone access for Chrome and Windows.
- Make sure `InputLanguage` is a valid browser language code.
- Confirm that ChromeDriver can be downloaded by `webdriver-manager`.

### Voice or TTS is not heard

- Check the Windows default output device.
- Confirm internet access for Edge TTS.
- Check that `AssistantVoice` contains a valid Edge voice name.
- Reinstall Pygame if the audio mixer reports an error.

### Automation does not work on Windows

Some functions in `Backend/Automation.py` use macOS commands such as `open -a` and `osascript`. Application opening and closing may require Windows-specific implementation.

## Known limitations

- Browser speech recognition depends on Selenium and Chrome.
- Real-time answers depend on search availability and API access.
- Cohere, Groq, and Hugging Face features require valid API keys.
- Some automation functions are macOS-oriented.
- Voice recognition may stop or fail if Chrome or microphone permissions are unavailable.
- Placeholder API keys do not provide live AI responses.
- The GUI and speech modules may need environment-specific adjustments.

## Security notes

- Keep API keys private.
- Do not upload `.env` or generated credentials.
- Review browser and automation permissions.
- Use only authorized applications and websites for automated actions.

## License

No license is currently specified in this repository. Use and distribution should be confirmed before publishing or sharing the project publicly.
