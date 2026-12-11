# AIRIS

A hands-free voice assistant for Windows. It keeps the microphone open, wakes when you say its name, and answers out loud. Speech in, speech out, with an optional browser page for a text view of the conversation.

The assistant's name and wake word come from `config.yaml`. The `main` branch ships it as "Sylvia"; the `AIRIS` branch renames it to "AIRIS" and loosens a few listening settings.

## What it does

- Wake word listening. It transcribes whatever it hears, starts a conversation when the wake word shows up, and stays in conversation mode until you say "exit", "bye" or "deactivate".
- Speech in, speech out. Google's speech recognition for input (`en-in`), Windows SAPI voices through `pyttsx3` for output. The voice is set in `config.yaml`, and `list_voice.py` prints the IDs installed on your machine.
- AI answers. Gemini (`gemini-1.5-flash`) when `GEMINI_API_KEY` is set, otherwise OpenAI (`gpt-3.5-turbo`) with `OPENAI_API_KEY`. With neither key it still runs the built-in commands below.
- Tools the model can call: Wikipedia lookup, web search, opening an application, sending a WhatsApp Desktop message. Gemini calls these itself through function calling.
- Direct voice commands, handled without the AI: WhatsApp messages ("message Prabhav hi on whatsapp"), Chrome control (open a site, search, new tab, close tab, back, refresh), opening apps, Wikipedia, web search, Word dictation mode, time and date. The fixed replies live in `get_custom_response()`.
- Browser page. `app.py` serves a Flask page on `127.0.0.1:5000` and forwards its buttons to a local API on port 5001.

One caveat on the browser page: `app.py` and `run_sylvia.py` expect `assistant.py` to expose that API on port 5001 (`--mode api`). The current `assistant.py` doesn't start one, so the page loads but its buttons have nothing to talk to. Running the assistant in the terminal is the working path.

## Requirements

- Windows. TTS uses SAPI voices, WhatsApp sending drives the WhatsApp Desktop app, and `pywin32` / `pythoncom` are Windows-only.
- Python 3.10 or newer.
- A microphone and speakers.
- WhatsApp Desktop, if you want the messaging commands.

## Setup

Install the dependencies:

```
pip install -r requirement.txt
```

Set the API keys as environment variables. They stay on your machine; nothing in this repo reads a committed key file.

PowerShell:

```
$env:GEMINI_API_KEY = "..."
$env:OPENAI_API_KEY = "..."
```

cmd.exe:

```
set GEMINI_API_KEY=...
set OPENAI_API_KEY=...
```

`GEMINI_API_KEY` is preferred when both are set. If you would rather keep the keys in a file, create `.env` next to `assistant.py` with the same names, one `KEY=value` per line. It is already in `.gitignore`.

Check `config.yaml` for the wake word, voice and microphone threshold, then run:

```
python assistant.py
```

Say the wake word, then talk. Say "exit" or "bye" to end the conversation.

Optional browser page, in a second terminal:

```
python app.py
```

See the caveat above before relying on it.

## Configuration

`config.yaml`, under `assistant`:

- `name`: what the assistant calls itself in the UI.
- `wake_word`: the word it listens for. Compared lowercase against the transcript.
- `voice_id`: Windows SAPI voice ID. `python list_voice.py` lists what you have.
- `microphone_energy_threshold`: raise it if noise sets it off, lower it if it misses you. Default 700.

`memory.json` holds the name and creator strings the assistant keeps.

## Other scripts

- `list_voice.py`: prints the installed TTS voices with their IDs.
- `enroll_voice.py`: records 6 seconds of speech and stores a SpeechBrain speaker embedding. It reads `embedding_file` from `config.yaml`, which the shipped config doesn't define, so add that key before running it.
- `test_tts.py`, `test_sapi_tts.py`, `test_mic_tts_conflict.py`: small checks for TTS output and for the microphone fighting the speaker.
- `run_sylvia.bat`: launches `run_sylvia.py`, which starts the backend and the web page together.

## Stack

Python, Flask, SpeechRecognition (Google Web Speech), pyttsx3 over Windows SAPI, google-generativeai and OpenAI, pyautogui for UI automation, PyYAML for config.
