# VORTEXA Development Plan

## Download the models
The model files are too big for GitHub, so they are not in this repo. The app needs at least one `.gguf` file in a `models/` folder next to `main.py`, or it quits at startup. Run this from the project folder to download the three models the app was built with (about 15 GB in total):

```bash
mkdir -p models
# Dolphin 3.0 (Llama 3.1 8B), 5.7 GB: the model the app starts with
curl -L -o models/Dolphin3.0-Llama3.1-8B_Q5_K_M.gguf \
  https://huggingface.co/bartowski/Dolphin3.0-Llama3.1-8B-GGUF/resolve/main/Dolphin3.0-Llama3.1-8B-Q5_K_M.gguf
# Gemma 4 12B, 7.7 GB
curl -L -o models/gemma-4-12B-it-Q4_K_M.gguf \
  https://huggingface.co/bartowski/gemma-4-12B-it-GGUF/resolve/main/gemma-4-12B-it-Q4_K_M.gguf
# Llama 3.2 3B, 2.3 GB: the smallest and fastest
curl -L -o models/Llama-3.2-3B-Instruct-Q5_K_M.gguf \
  https://huggingface.co/bartowski/Llama-3.2-3B-Instruct-GGUF/resolve/main/Llama-3.2-3B-Instruct-Q5_K_M.gguf
```

- You only need one model to start. The app opens with `Dolphin3.0-Llama3.1-8B_Q5_K_M.gguf` if it is there, and otherwise with the first model in A-to-Z order.
- Keep the file names above. The Dolphin file is saved with `_Q5_K_M`, not `-Q5_K_M` as on Hugging Face, because `default_model_file` in `llm.py` looks for that exact name.
- Once the app is running, you can add more models from the model menu at the top of the window: **Add a model from Hugging Face…**. Look for pages with GGUF in the name; Q4_K_M or Q5_K_M files are a good balance of size and quality.

App location: `~/Projects/Python-II-class/Vortexa` (renamed from `Llama3 Model`; branch `llama3-customtkinter`). Run with `python main.py` from inside that folder using its `.venv`.

## Decisions (Oct 8, 2026)
- Keep building in place in the class repo.
- Chat uses message cards (CTkFrame per message) in a CTkScrollableFrame.
- Code split into modules: `main.py`, `llm.py`, `theme.py`, `logo.py`, `icons.py`, `ui/` (sidebar, header, chat_view, input_bar, widgets).
- Generation stays on the GUI thread with `update()` for now; threading is its own later milestone.
- Theme lives in `assets/theme.json` ("Cosmic Gateway"). Icons: Lucide (ISC) as white PNGs tinted at runtime. Wordmark: Orbitron (OFL) drawn with Pillow.
- CustomTkinter limits: no see-through frames (nebula can't show behind rounded panels) and no real glow (faked with a dim outer border + bright inner border via `GlowCard`).
- Code is commented line-by-line in beginner-friendly style for learning.

## Decisions (Dec 10, 2026) — clicks
- **Python 3.12+ from python.org is required** (the `.venv` now uses Python 3.14, Tcl/Tk 8.6.17). The old python.org Python 3.10 came with Tcl/Tk 8.6.12, which drops mouse clicks on newer macOS: hover works but clicks never reach Python. Check with `python -c "import tkinter; print(tkinter.Tcl().eval('info patchlevel'))"` (must be 8.6.13+). The old venv was kept as `.venv-old`.
- All custom clickable cards (sidebar nav, conversations, + button, character cards, model card) use `make_clickable()` in `ui/widgets.py`: they fire on mouse **release**, check the **pointer position** (`winfo_pointerxy`) against the card's rectangle, and run the command with `after_idle`. Never fire on mouse-down (changing pages or opening menus while the button is held makes Tk lose the release) and never trust `event.x_root/y_root` on the release (wrong on macOS).
- `make_buttons_easy_to_click()` patches every CTkButton the same way (fixes buttons that appear under a still mouse).
- `click_debug` in `ui/widgets.py` logs every click to `click_debug.log` when set to True (off by default).

## Group chat and voice (Dec 10, 2026)
- **Group chat:** a conversation has a `cast` (everyone in it) and a lead (`character`). On the Characters page, click a card to bring them in, again to make them the lead, again to drop them. The lead answers in full (`max_output_tokens`), then each other character adds one short comment (`comment_max_tokens` = 90 in `llm.py`). Other characters' lines reach the model as "Name: text" on the user side; `stop=` and `without_name_in_front()` keep each character from writing for the others.
- **Voice Output:** the speaker button in the input bar. Uses the Mac's built-in `say`, one voice per character (`character_voices` in `voice.py`). Sending a message or turning the speaker off stops the talking.
- **Listen:** the mic button. Click to start, click to stop; `faster-whisper` (`base.en`, runs offline) turns it into text and sends it. Needs `pip install sounddevice faster-whisper`, and the terminal needs microphone permission in System Settings > Privacy & Security > Microphone. First use downloads the speech model (~140 MB).
- Backup of the code from before this change: `backup_before_group_voice/`.

## Xode personal assistant and memory (Dec 10, 2026)
- **Xode** is a character like the others: persona in `assets/doc/characters/xode.txt`, picture `assets/doc/avatar-images/xode.jpeg`. It replaced the earlier Xcode/Jerrod character (old files in `backup_before_xode/`).
- Characters listed in `personal.assistant_ids` (only `xode`) also get the contents of the `personal/` folder in their system prompt: `my_profile.txt`, `my_goals.txt` and `memories.json`. Lines starting with `#` in the text files are notes and are not sent. Files are re-read on every message.
- **Memory needs your click:** Xode may end a reply with `[REMEMBER kind: text]` (kinds: fact, preference, goal, progress, idea). The app hides the line and shows a "Save to memory?" bar; only Save writes to `memories.json`. "idea" = suggestions/future plans, kept separate from confirmed memories.
- **Memory page** (sidebar): open the profile/goals files, add/edit/delete memories, "Chat with Xode". A broken `memories.json` is kept as `memories.json.broken-<time>` and memory starts fresh.
- The terminal log prints prompt sizes only, never prompt text (personal info stays out of logs).
- Backup of the code from before this change: `backup_before_xode/`.

## Milestones
1. **Main chat interface** — DONE: sidebar (logo, wordmark, nav, in-memory conversations), model header with real metadata, message cards with streaming + token stats + copy/rate, input bar with placeholder, live token counter, Enter/Shift+Enter, Send. Backups of the old files in `backup/`.
2. **Threaded generation + Stop button** — background thread + queue so the window stays responsive.
3. **Conversation memory** — send prior turns to the model using the ChatML template; raise `n_ctx` and max output; context-usage meter.
4. **Models page + model switcher** — list `.gguf` files, load/unload, header dropdown works.
5. **Presets & Settings** — temperature/top_p/top_k/repeat penalty presets wired to the Default dropdown; settings saved to JSON.
6. **Save conversations** — JSON on disk, rename/delete via the ⋮ menu.
7. **Prompts library** — system prompts / templates.
8. **RAG & Documents + Knowledge Base** — attach files, embeddings, RAG toggle.
9. **Web Search toggle**.
10. **Polish** — custom window chrome, background art, markdown rendering in answers.
