# VORTEXA

Desktop local-LLM assistant with role-play characters, group chat, voice in and out, web search and a personal assistant that remembers what you approve.

**Objectives:** AI 2, AI 6  
**Status:** Public source on GitHub (JerrodBolton/Vortexa); language evaluation pending  
**Tools:** Python 3.14, CustomTkinter, llama-cpp-python, Pillow, faster-whisper, sounddevice, ddgs; GGUF models

## Review links

- [GitHub repository](https://github.com/JerrodBolton/Vortexa)
- [Inspected snapshot](https://github.com/JerrodBolton/Vortexa/tree/ea429bce596a521e3efbf08be0eea50c6726bdd7)
- [Commit history](https://github.com/JerrodBolton/Vortexa/commits/main/)
- [Source code: main.py](https://github.com/JerrodBolton/Vortexa/blob/ea429bce596a521e3efbf08be0eea50c6726bdd7/main.py)
- [Source code: llm.py](https://github.com/JerrodBolton/Vortexa/blob/ea429bce596a521e3efbf08be0eea50c6726bdd7/llm.py)
- [Source code: voice.py](https://github.com/JerrodBolton/Vortexa/blob/ea429bce596a521e3efbf08be0eea50c6726bdd7/voice.py)
- [Source code: websearch.py](https://github.com/JerrodBolton/Vortexa/blob/ea429bce596a521e3efbf08be0eea50c6726bdd7/websearch.py)
- [Source code: personal.py](https://github.com/JerrodBolton/Vortexa/blob/ea429bce596a521e3efbf08be0eea50c6726bdd7/personal.py)
- [Source code: hub.py](https://github.com/JerrodBolton/Vortexa/blob/ea429bce596a521e3efbf08be0eea50c6726bdd7/hub.py)
- [Dependencies: requirements.txt](https://github.com/JerrodBolton/Vortexa/blob/ea429bce596a521e3efbf08be0eea50c6726bdd7/requirements.txt)
- [Development plan and model download steps: readme.md](https://github.com/JerrodBolton/Vortexa/blob/ea429bce596a521e3efbf08be0eea50c6726bdd7/readme.md)
- [Earlier version (November 2026): Python-II-class/Vortexa IIII](https://github.com/JerrodBolton/Python-II-class/tree/11bb8112f01da9d7c5331e08954aa438f09e5ba1/Vortexa%20IIII)

## Present in the reviewed source (December 2026)

- Streamed replies on a background thread, with token count, speed and timing; full conversation history trimmed to a 4,096-token context.
- Model switching between local GGUF files, plus searching and downloading models from Hugging Face inside the app.
- Six characters with their own personas and pictures, picked on a Characters page.
- Group chat: a lead character answers in full and the others each add one short comment.
- Voice output with the macOS `say` command (one voice per character) and offline voice input with faster-whisper.
- `/search` web search with DuckDuckGo (ddgs), with the results handed to the model.
- Xode, a personal-assistant character that reads the user's profile, goals and saved memories. Memories are saved only after the user clicks Save, and a Memory page edits them.

## Next work

- [x] Add screenshots of Xode, group chat and `/search` (Dec 11, 2026).
- [ ] Add screenshots of the Characters page, the Memory page and voice in use.
- [ ] Save before/after NLP behavior tests and document personal contribution.
- [ ] Remaining milestones: save conversations to disk, presets and settings, prompts library, documents and RAG.
- [ ] Demonstrate LLM integration for AI 6; does not itself supply genetic algorithms.

## Evidence boundary

Model weights are not in the repository; the readme gives download steps for the three models used. Configuration and source are evidence of integration code, not of measured performance. The Python-II-class folders are earlier iterations of the same project.

## Running it

Clone https://github.com/JerrodBolton/Vortexa, create a `.venv` with Python 3.12 or newer from python.org, run `pip install -r requirements.txt`, download at least one model into `models/` using the steps in its readme, then run `python main.py`. The mic button also needs microphone permission for the terminal in System Settings > Privacy & Security > Microphone.

## Project folder

- `index.html` — the VORTEXA page on the website
- `images/VORTEXA_logo.png` — full-size logo
- `images/vortexa-logo-web.jpg` — smaller logo used on the website
- `images/vortexa-xode-streaming.jpg`, `vortexa-group-chat.jpg`, `vortexa-web-search.jpg` — December screenshots (1600 px web copies; the full-size originals are the `Screenshot 2026-12-11 …` files, kept out of git)
- `images/` — screenshots, logos, diagrams and other pictures
- `code/` — working code. The current code is on GitHub at https://github.com/JerrodBolton/Vortexa; clone it or copy files here to work on it
- `docs/` — notes, test results, write-ups and other evidence
- `docs/development-plan.md` — copy of the app's readme from the Vortexa repo: decisions, features, milestones and model download steps (Dec 11, 2026)

---

- [All projects and the Boards plan](../../README.md#5-boards-project-plan--ai-and-acs)
- [Project page on the website](index.html)
