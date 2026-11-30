# ⚡ AI-Powered Voice Assistant

### An Intelligent Desktop Assistant Powered by Google Gemini AI

A multilingual, AI-powered desktop voice assistant built using Python and Google's Gemini LLM. The application combines natural language processing, speech recognition, text-to-speech, desktop automation, system monitoring, and conversational AI into a single interactive interface.

Unlike a conventional chatbot, this assistant can understand voice commands, perform system-level operations, interact with web and office utilities, monitor CPU and RAM usage, and answer general questions using an LLM-powered conversational engine.

---

## 🌟 Project Overview

The **AI-Powered Voice Assistant** is designed to bridge the gap between conversational artificial intelligence and practical desktop automation.

It follows an intelligent command-routing architecture that prioritizes predefined system, web, and office operations before forwarding general queries to Google Gemini.

The application supports both voice-based and text-based interaction, allowing users to communicate naturally without relying exclusively on a keyboard.

### Key Highlights

- 🤖 **LLM Integration:** Google Gemini API for intelligent conversational responses.
- 🎙️ **Voice Interaction:** Speech-to-text and text-to-speech capabilities.
- 🌍 **Multilingual Support:** English, Hindi, Spanish, and Urdu.
- 💻 **Desktop Automation:** Execute supported operating system commands through natural language.
- 🌐 **Web Utilities:** Handle supported web and media-related commands.
- 📄 **Office Utilities:** Perform supported office-related operations.
- 📊 **System Monitoring:** Real-time CPU and RAM usage monitoring.
- 🖥️ **Interactive GUI:** Dark-themed desktop interface built using CustomTkinter.
- ⌨️ **Global Hotkey:** Activate voice interaction using `Ctrl + Alt + Space`.

---

## 🚀 Features

### 1. Artificial Intelligence & Conversational Engine

Powered by Google's Gemini API, the assistant can handle general-purpose conversational queries.

It can:
- Answer informational and knowledge-based questions.
- Perform calculations and reasoning tasks.
- Explain technical concepts.
- Generate contextual responses.
- Handle general conversations.
- Respond through both text and speech.

The Gemini integration acts as the fallback intelligence layer whenever a user query does not match a predefined automation command.

### 2. Voice Recognition & Speech Synthesis

The assistant supports voice-based communication through its speech recognition and text-to-speech modules.

**Speech-to-Text (STT)**
- Captures spoken user commands.
- Converts speech into text.
- Supports multiple configured languages.

**Text-to-Speech (TTS)**
- Converts AI-generated responses into spoken output.
- Uses language-specific voice configurations.
- Provides a more natural conversational experience.

### 3. Multilingual Interaction

The application currently provides four language configurations:

| Language | Recognition Locale |
|---|---|
| English | en-IN |
| Hindi | hi-IN |
| Spanish | es-ES |
| Urdu | ur-PK |

Users can switch the active language through the graphical interface.

### 4. Desktop & Operating System Automation

The assistant includes a dedicated system utilities module for handling supported OS-related commands.

The command-processing architecture allows users to interact with system utilities through natural language rather than manually navigating different applications.

### 5. Web & Media Utilities

A dedicated web and media module handles supported browser, web, and media-related commands.

This separates web-related functionality from the core conversational engine, making the application easier to maintain and extend.

### 6. Office Automation

The office tools module provides a separate command-handling layer for supported office-related operations.

This modular approach makes it possible to extend the assistant with additional productivity features.

### 7. Real-Time System Monitoring

The application uses `psutil` to monitor system resource consumption.

The graphical interface displays:

- CPU utilization (%)
- RAM utilization (%)

System telemetry is refreshed periodically, providing users with a live overview of their computer's resource usage.

### 8. Interactive Desktop Interface

The GUI is developed using **CustomTkinter**.

It includes:
- Dark-themed interface.
- Dedicated voice interaction button.
- Text input for manual commands.
- Conversation and activity log.
- Language selection dropdown.
- CPU and RAM monitoring.
- Global keyboard shortcut integration.

---

## 🏗️ System Architecture

The project follows a modular architecture that separates the graphical interface, AI reasoning, speech processing, authentication, and utility operations.

### Command Processing Pipeline

```mermaid
flowchart TD
    A([User Input]) --> B{Input Method}
    B -->|Voice| C[Speech Recognition]
    B -->|Text| D[Text Input]
    C --> E[Recognized Text]
    D --> E
    E --> F[Command Processing Pipeline]

    F --> G{System Command?}
    G -->|Yes| H[OS Utilities]

    G -->|No| I{Web Command?}
    I -->|Yes| J[Web & Media Utilities]

    I -->|No| K{Office Command?}
    K -->|Yes| L[Office Tools]

    K -->|No| M[Google Gemini LLM]

    H --> N[Response]
    J --> N
    L --> N
    M --> N

    N --> O[GUI Activity Log]
    O --> P[Text-to-Speech]
```

### Modular Architecture

```text
AI-powered-voice-assistant/
│
├── auth/
│   └── Authentication-related modules
│
├── brain/
│   └── llm_chat.py
│       └── Gemini conversational engine
│
├── services/
│   ├── os_utilities.py
│   ├── web_media.py
│   └── office_tools.py
│
├── voice/
│   ├── stt.py
│   └── tts.py
│
├── config.py
├── gui.py
├── main.py
├── old_main.py
│
├── API.txt                 # Local API key configuration
└── README.md
```

*Note: The directory descriptions above represent the intended module responsibilities.*

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Google Gemini API | Large Language Model integration |
| CustomTkinter | Desktop GUI |
| Speech Recognition | Voice input processing |
| Text-to-Speech | Spoken AI responses |
| psutil | CPU and RAM monitoring |
| threading | Background task execution |
| keyboard | Global keyboard shortcuts |

---

## ⚙️ Installation & Setup

Follow these steps to run the project locally.

### Prerequisites

- Python 3.10 or later recommended.
- A working microphone.
- Internet connection.
- Google Gemini API key.

### Step 1: Clone the Repository

```bash
git clone https://github.com/Mohd-adnan1/AI-powered-voice-assistant.git
```

Navigate into the project directory:

```bash
cd AI-powered-voice-assistant
```

### Step 2: Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### Step 3: Install Dependencies

Install the dependencies required by the project.

```bash
pip install customtkinter keyboard psutil google-generativeai SpeechRecognition edge-tts
```

Depending on the speech recognition backend and audio configuration, additional audio dependencies or system libraries may be required.

### Step 4: Configure Your Gemini API Key

Obtain an API key from:

https://aistudio.google.com/apikey

Configure the key using either of the following methods.

**Option A: Environment Variable (Recommended)**

Windows PowerShell:

```powershell
$env:GEMINI_API_KEY="YOUR_API_KEY"
```

Linux / macOS:

```bash
export GEMINI_API_KEY="YOUR_API_KEY"
```

**Option B: Local API.txt**

Create a file named `API.txt` in the project root directory and paste your API key inside it.

```text
YOUR_GEMINI_API_KEY
```

Never upload your actual API key or other credentials to GitHub.

### Step 5: Launch the Assistant

```bash
python main.py
```

The graphical interface should now launch.

---

## 🎮 How to Use

1. Launch the application using `python main.py`.
2. Select your preferred language from the language dropdown.
3. Click **START LISTENING** to interact through voice.
4. Alternatively, type your command in the text input field.
5. Press Enter or click Send.
6. View the assistant's responses in the activity log.

### Global Voice Activation

Use the following keyboard shortcut:

`CTRL + ALT + SPACE`

This activates the voice-listening functionality without requiring you to click the microphone button manually.

---

## 🔐 Security Considerations

The application uses API credentials and local configuration values.

For security:

- Keep your Gemini API key private.
- Never commit `API.txt` containing actual credentials.
- Use environment variables for sensitive configuration.
- Avoid hardcoding application passwords in publicly accessible source code.
- Review system automation commands before executing them.

---

## 🔮 Future Improvements

The project can be extended with several additional capabilities:

- [ ] Wake-word detection for hands-free activation.
- [ ] Persistent conversational memory.
- [ ] Advanced context-aware command interpretation.
- [ ] More sophisticated natural-language OS automation.
- [ ] Plugin-based architecture for external applications.
- [ ] Improved error handling and command confirmation.
- [ ] Customizable AI personalities.
- [ ] Additional language and voice support.
- [ ] Offline speech recognition.
- [ ] Improved GUI animations and visual feedback.
- [ ] Voice-controlled application launching.
- [ ] Conversation history and session management.

---

## 🧠 Learning Outcomes

This project explores the practical integration of multiple software engineering and artificial intelligence concepts:

- Working with Large Language Model APIs.
- Speech recognition and speech synthesis.
- Natural Language Processing.
- Modular Python application architecture.
- GUI development using CustomTkinter.
- Multithreading and background execution.
- Operating system interaction.
- API integration and configuration management.
- Real-time system monitoring.

---

## 👨‍💻 Author

**Mohd Adnan**

GitHub: [@Mohd-adnan1](https://github.com/Mohd-adnan1)

Project Repository: [AI-Powered Voice Assistant](https://github.com/Mohd-adnan1/AI-powered-voice-assistant)

---

## ⭐ Support

If you find this project interesting, consider giving the repository a ⭐ on GitHub.

Suggestions, improvements, and contributions are welcome!

---

*Built with Python, Gemini AI, and a passion for intelligent automation.*
