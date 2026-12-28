# Jarvis Project - Complete Changes Documentation

## Date: 26 July 2026
## Platform: macOS (Originally Windows project)

---

## 1. Duplicate Code Removed

### Backend/Chatbot.py
**Issue:** Poori file 2 baar copy-paste hui thi.

**Removed duplicate code:**
- Imports block (groq, json, datetime, dotenv)
- Environment variables loading
- Variables (Username, Assistantname, GroqAPIKey)
- Groq client initialization
- Messages list
- System message
- SystemChatBot list
- ChatLog.json loading try/except block
- RealtimeInformation() function
- AnswerModifier() function
- ChatBot() function
- `if __name__ == "__main__"` block

**Result:** File 229 lines se 117 lines ho gayi. Logic same hai.

---

### Backend/Automation.py
**Issue:** `import webbrowser` duplicate tha.

**Removed:**
```python
import webbrowser  # duplicate, webopen already imported
```

---

## 2. Windows-Style Paths Fixed

Sabhi files mein Windows-style backslash paths (`\`) the jo Mac/Linux pe kaam nahi karte.

| File | Before | After |
|------|--------|-------|
| Frontend/GUI.py | `rf"{current_dir}\Frontend\Files"` | `os.path.join(current_dir, "Frontend", "Files")` |
| Frontend/GUI.py | `rf"{current_dir}\Frontend\Graphics"` | `os.path.join(current_dir, "Frontend", "Graphics")` |
| Frontend/GUI.py | `rf'{TempDirPath}\Mic.data'` | `os.path.join(TempDirPath, 'Mic.data')` (2 functions) |
| Frontend/GUI.py | `rf'{TempDirPath}\Status.data'` | `os.path.join(TempDirPath, 'Status.data')` (2 functions) |
| Frontend/GUI.py | `rf'{TempDirPath}\Responses.data'` | `os.path.join(TempDirPath, Responses.data')` |
| Backend/SpeechToText.py | `r"Data\Voice.html"` | `"Data/Voice.html"` |
| Backend/TextToSpeech.py | `r"Data\speech.mp3"` | `"Data/speech.mp3"` (3 jagah) |
| Backend/RealtimeSearchEngine.py | `r"Data\ChatLog.json"` | `"Data/ChatLog.json"` (4 jagah) |
| Backend/Chatbot.py | `r"Data\ChatLog.json"` | `"Data/ChatLog.json"` (4 jagah) |
| Backend/Automation.py | `rf"Data\{Topic...}.txt"` | `f"Data/{Topic...}.txt"` (2 jagah) |
| Backend/ImageGeneration.py | `fr"Data\{prompt...}.jpg"` | `f"Data/{prompt...}.jpg"` |
| Backend/ImageGeneration.py | `r"Frontend\Files\ImageGeneration.data"` | `"Frontend/Files/ImageGeneration.data"` (2 jagah) |
| Backend/ImageGeneration.py | `r"Data"` | `"Data"` |

---

## 3. Missing Files Added

| File | Purpose |
|------|---------|
| Backend/__init__.py | Python package identification (empty file) |
| Frontend/__init__.py | Python package identification (empty file) |

---

## 4. Deprecated Model Names Updated

| File | Before (Old) | After (New) |
|------|--------------|-------------|
| Backend/Model.py | `command-r-plus` | `command-r-08-2024` |
| Backend/Chatbot.py | `llama3-70b-8192` | `llama-3.3-70b-versatile` |
| Backend/RealtimeSearchEngine.py | `llama3-70b-8192` | `llama-3.3-70b-versatile` |
| Backend/Automation.py | `llama3-70b-8192` | `llama-3.3-70b-versatile` |

**Reason:** Old model names are deprecated and no longer available on APIs.

---

## 5. Chatbot.py Retry Limit Added

**Before:** Infinite recursion on API errors (no retry limit).
**After:** Maximum 3 retries, then returns error message.

**Code added (Backend/Chatbot.py):**
```python
def ChatBot(Query, retry_count=0):
    MAX_RETRIES = 3
    try:
        # ... existing code ...
    except Exception as e:
        if retry_count < MAX_RETRIES:
            print(f"Error: {e}. Retrying... ({retry_count + 1}/{MAX_RETRIES})")
            with open("Data/ChatLog.json", "w") as f:
                dump([], f, indent=4)
            return ChatBot(Query, retry_count + 1)
        else:
            return "Sorry, I'm having trouble connecting. Please try again later."
```

---

## 6. pywhatkit Removed - Replaced with webbrowser

**Backend/Automation.py:**

| Before | After |
|--------|-------|
| `from pywhatkit import search, playonyt` | Removed |
| `search(Topic)` | `webbrowser.open(f"https://www.google.com/search?q={Topic}")` |
| `playonyt(query)` | `webbrowser.open(f"https://www.youtube.com/results?search_query={query}")` |
| No `import webbrowser` | Added `import webbrowser` |

**Reason:** pywhatkit hangs on import due to network check (`requests.get("https://google.com")` times out).

**Requirements.txt:** Removed `pywhatkit` from dependencies.

---

## 7. SpeechToText.py Completely Rewritten

**BEFORE (Selenium-based - did NOT work):**
```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.chrome.service import Service
from selenium.webdriver.chrome.options import Options
from webdriver_manager.chrome import ChromeDriverManager
from dotenv import dotenv_values
import os
import mtranslate as mt

# ... HtmlCode for webkitSpeechRecognition ...
# ... wrote HTML to Data/Voice.html ...
# ... used Chrome headless to open HTML and click buttons ...

chrome_options = Options()
chrome_options.binary_location = "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
chrome_options.add_argument("--headless=new")
chrome_options.add_argument("--use-fake-ui-for-media-stream")
chrome_options.add_argument("--use-fake-device-for-media-stream")
driver = webdriver.Chrome(service=Service(ChromeDriverManager().install()), options=chrome_options)

def SpeechRecognition():
    driver.get("file://" + Link)
    time.sleep(2)
    driver.find_element(by=By.ID, value="start").click()
    while True:
        Text = driver.find_element(by=By.ID, value="output").text
        if Text:
            driver.find_element(by=By.ID, value="end").click()
            return QueryModifier(Text)
```

**AFTER (speech_recognition library - WORKS):**
```python
import speech_recognition as sr
from dotenv import dotenv_values
import mtranslate as mt
import os

env_vars = dotenv_values(".env")
InputLanguage = env_vars.get("InputLanguage")

current_dir = os.getcwd()
TempDirPath = os.path.join(current_dir, "Frontend", "Files")

def SetAssistantStatus(Status):
    with open(os.path.join(TempDirPath, "Status.data"), "w", encoding='utf-8') as file:
        file.write(Status)

def QueryModifier(Query):
    new_query = Query.lower().strip()
    query_words = new_query.split()
    question_words = ["how", "what", "who", "where", "when", "why", "which", "whose", "whom", "can you", "what's", "where's", "how's"]
    if any(word + " " in new_query for word in question_words):
        if query_words[-1][-1] in ['.', '?', '!']:
            new_query = new_query[:-1] + "?"
        else:
            new_query += "?"
    else:
        if query_words[-1][-1] in ['.', '?', '!']:
            new_query = new_query[:-1] + "."
        else:
            new_query += "."
    return new_query.capitalize()

def UniversalTranslator(Text):
    try:
        english_translation = mt.translate(Text, "en", "auto")
        return english_translation.capitalize()
    except Exception:
        return Text.capitalize()

def SpeechRecognition():
    recognizer = sr.Recognizer()
    with sr.Microphone() as source:
        SetAssistantStatus("Listening ...")
        recognizer.adjust_for_ambient_noise(source, duration=0.5)
        print("Listening...")
        audio = recognizer.listen(source, timeout=10, phrase_time_limit=10)
    try:
        SetAssistantStatus("Recognizing ...")
        print("Recognizing...")
        Text = recognizer.recognize_google(audio, language=InputLanguage)
        print(f"Recognized: {Text}")
        if InputLanguage.lower() == "en" or "en" in InputLanguage.lower():
            return QueryModifier(Text)
        else:
            SetAssistantStatus("Translating ...")
            return QueryModifier(UniversalTranslator(Text))
    except sr.WaitTimeoutError:
        print("No speech detected within timeout.")
        return None
    except sr.UnknownValueError:
        print("Could not understand audio.")
        return None
    except sr.RequestError as e:
        print(f"Could not request results; {e}")
        return None

if __name__ == "__main__":
    while True:
        Text = SpeechRecognition()
        if Text:
            print(Text)
```

**Removed:** All Selenium code, ChromeDriver, HTML file writing, webkitSpeechRecognition.
**Added:** speech_recognition library with pyaudio for direct microphone access.

---

## 8. ImageGeneration.py Loop Guarded

**BEFORE:** `while True` loop import pe hi chalta tha - infinite "not enough values to unpack" errors.

**AFTER:** Loop ko `if __name__ == "__main__":` se guard kiya.

**Code changed (Backend/ImageGeneration.py):**
```python
# BEFORE:
while True:
    try:
        with open("Frontend/Files/ImageGeneration.data", "r") as f:
            Data: str = f.read()
        Prompt, Status = Data.split(",")
        # ...

# AFTER:
if __name__ == "__main__":
    while True:
        try:
            with open("Frontend/Files/ImageGeneration.data", "r") as f:
                Data: str = f.read()
            Prompt, Status = Data.split(",")
            # ...
```

---

## 9. mtranslate SSL Error Handled

**Issue:** `mtranslate` library throws `SSL: CERTIFICATE_VERIFY_FAILED` on macOS.

**Fix:** Added try/except in UniversalTranslator function.

```python
def UniversalTranslator(Text):
    try:
        english_translation = mt.translate(Text, "en", "auto")
        return english_translation.capitalize()
    except Exception:
        # If translation fails (e.g., SSL error), return original text
        return Text.capitalize()
```

---

## 10. Packages Installed/Removed

### Installed:
```
PyQt5
python-dotenv
groq
cohere
rich
bs4
pillow
requests
googlesearch-python
selenium
mtranslate
pygame
edge-tts
webdriver-manager
pyobjc-framework-Speech
SpeechRecognition
pyaudio
```

### Removed:
```
AppOpener (Windows-only)
keyboard (Windows-only)
pywhatkit (hangs on import)
```

### System Package (brew):
```
portaudio (required for pyaudio to build)
```

---

## 11. Chrome Binary Path (Selenium - now removed)

**File:** Backend/SpeechToText.py (REWRITTEN - no longer uses Selenium)
```python
# BEFORE:
chrome_options.binary_location = "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
```

This is no longer needed since SpeechToText.py was rewritten to use speech_recognition library.

---

## 12. AppOpener Replaced with Mac subprocess

| Before (Windows) | After (Mac) |
|-------------------|-------------|
| `from AppOpener import close, open as appopen` | Removed |
| `appopen(app, match_closest=True, output=True, throw_error=True)` | `subprocess.Popen(["open", "-a", app])` |
| `close(app, match_closest=True, output=True, throw_error=True)` | `subprocess.run(["osascript", "-e", f'quit app "{app}"'])` |

---

## 13. keyboard Library Replaced with osascript

| Before (Windows) | After (Mac) |
|-------------------|-------------|
| `import keyboard` | Removed |
| `keyboard.press_and_release("volume mute")` | `subprocess.run(["osascript", "-e", "set volume output muted true"])` |
| `keyboard.press_and_release("volume up")` | `subprocess.run(["osascript", "-e", "set volume output volume (output volume of (get volume settings) + 10)"])` |
| `keyboard.press_and_release("volume down")` | `subprocess.run(["osascript", "-e", "set volume output volume (output volume of (get volume settings) - 10)"])` |

---

## 14. Notepad Replaced with Mac Default Editor

| Before (Windows) | After (Mac) |
|-------------------|-------------|
| `subprocess.Popen(['notepad.exe', File])` | `subprocess.Popen(["open", File])` |

---

## 15. GUI.py ShowTextToScreen Path Fixed

**File:** Frontend/GUI.py
```python
# BEFORE:
File = open(rf'{TempDirPath}\Responses.data', "w", encoding='utf-8')

# AFTER:
File = open(os.path.join(TempDirPath, 'Responses.data'), "w", encoding='utf-8")
```

---

## 16. GUI.py ShowChatsOnGUI Path Fixed

**File:** Frontend/GUI.py
```python
# BEFORE:
File = open(rf'{TempDirPath}\Database.data', "r", encoding='utf-8')
File = open(rf'{TempDirPath}\Responses.data', "w", encoding='utf-8')

# AFTER:
File = open(os.path.join(TempDirPath, 'Database.data'), "r", encoding='utf-8')
File = open(os.path.join(TempDirPath, 'Responses.data'), "w", encoding='utf-8")
```

---

## 17. GUI.py TempDirectoryPath Fixed

**File:** Frontend/GUI.py
```python
# BEFORE:
def TempDirectoryPath(Filename):
    Path = rf"{TempDirPath}\{Filename}"
    return Path

# AFTER:
def TempDirectoryPath(Filename):
    Path = os.path.join(TempDirPath, Filename)
    return Path
```

---

## 18. GUI.py GraphicsDirectoryPath Fixed

**File:** Frontend/GUI.py
```python
# BEFORE:
def GraphicsDirectoryPath(Filename):
    Path = rf"{GraphicsDirPath}\{Filename}"
    return Path

# AFTER:
def GraphicsDirectoryPath(Filename):
    Path = os.path.join(GraphicsDirPath, Filename)
    return Path
```

---

## 19. Main.py ImageGeneration subprocess

**File:** Main.py
```python
# BEFORE:
p1 = subprocess.Popen(['python3', 'Backend/ImageGeneration.py'], ...)

# NOTE: This uses 'python3' which may not work in venv.
# Consider changing to:
p1 = subprocess.Popen([sys.executable, 'Backend/ImageGeneration.py'], ...)
```

---

## 20. Requirements.txt Updated

**BEFORE:**
```
PyQt5
python-dotenv
groq
cohere
rich
pywhatkit
bs4
pillow
requests
googlesearch-python
selenium
mtranslate
pygame
edge-tts
webdriver-manager
AppOpener
keyboard
```

**AFTER:**
```
PyQt5
python-dotenv
groq
cohere
rich
bs4
pillow
requests
googlesearch-python
selenium
mtranslate
pygame
edge-tts
webdriver-manager
SpeechRecognition
pyaudio
```

**Removed:** AppOpener, keyboard, pywhatkit
**Added:** SpeechRecognition, pyaudio

---

## How to Set Up on Windows (OpenCode)

### 1. Install Python packages:
```bash
pip install -r Requirements.txt
```

### 2. Install system packages (if pyaudio fails):
```bash
# Windows: May need Visual C++ Build Tools
# Or download pre-built wheel from: https://www.lfd.uci.edu/~gohlke/pythonlibs/
pip install PyAudio‑0.2.14‑cp310‑cp310‑win_amd64.whl
```

### 3. Create .env file in project root:
```
Username=YourName
Assistantname=Jarvis
GroqAPIKey=your_groq_api_key
CohereAPIKey=your_cohere_api_key
```

### 4. Create Frontend/.env file:
```
AssistantVoice=en-US-GuyNeural
InputLanguage=en-US
```

### 5. Create empty data files:
```bash
mkdir -p Data
mkdir -p Frontend/Files
touch Data/ChatLog.json
echo "[]" > Data/ChatLog.json
echo "False" > Frontend/Files/Mic.data
echo "Available ..." > Frontend/Files/Status.data
echo "" > Frontend/Files/Responses.data
echo "" > Frontend/Files/Database.data
echo "False,False" > Frontend/Files/ImageGeneration.data
```

### 6. Run the project:
```bash
python Main.py
```

---

## Summary of All Files Changed

| File | Changes Made |
|------|-------------|
| Backend/Chatbot.py | Removed duplicate code, fixed paths, updated model name, added retry limit |
| Backend/Automation.py | Removed pywhatkit, replaced with webbrowser, fixed paths, updated model name, replaced AppOpener/keyboard |
| Backend/SpeechToText.py | COMPLETELY REWRITTEN: Selenium → speech_recognition library |
| Backend/TextToSpeech.py | Fixed Windows paths |
| Backend/Model.py | Updated deprecated model name |
| Backend/RealtimeSearchEngine.py | Fixed paths, updated model name |
| Backend/ImageGeneration.py | Fixed paths, guarded while loop with `if __name__` |
| Frontend/GUI.py | Fixed all Windows paths (Mic.data, Status.data, Responses.data, Database.data, TempDirPath, GraphicsDirPath) |
| Main.py | Fixed paths |
| Requirements.txt | Removed AppOpener/keyboard/pywhatkit, added SpeechRecognition/pyaudio |
| Backend/__init__.py | Created (empty) |
| Frontend/__init__.py | Created (empty) |
| CHANGES.md | This file - complete documentation |
