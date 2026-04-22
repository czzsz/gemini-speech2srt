# CLAUDE.md

Guidance for AI assistants working in this repository.

## Project overview

`gemini-speech2srt` is a Chinese-language PySide6 desktop application (v0.3) that transcribes audio/video files into time-accurate `.srt` subtitles using Google's Gemini API. To keep timestamps accurate, audio is VAD-segmented locally (via `faster-whisper`'s VAD) before each chunk is sent to Gemini individually — rather than sending the full file and trusting Gemini's timeline.

End users run a Windows pre-packaged `app.exe` or `python3 app.py` from source. There are no automated tests, no linter config, and no build scripts in the tree.

## Runtime pipeline

`TaskThread.run()` in `app.py` processes each input file sequentially:

1. **Decode to WAV** — `ffmpeg -i <file> -ac 1 -ar 16000 -vn <tmp>.wav` (mono, 16 kHz).
2. **VAD segmentation** — `cut_audio()` uses `faster_whisper.vad.get_speech_timestamps` on the decoded audio, then `pydub.AudioSegment` slices each speech span into its own WAV under `tmp/<timestamp>/<start>_<end>.wav`.
3. **Batch to Gemini** — segments are chunked in groups of 20 (`seg_list[i:i+20]`). Each batch is sent as a single chat turn, with all wav bytes as user `parts` and `cfg.prompt_gemini` as the message. API keys rotate round-robin (pop front, append back) between batches.
4. **Parse response** — regex `<audio_text>(.*?)</audio_text>` extracts one string per input segment; position `j` in the response maps to `seg_group[j]`'s timestamps.
5. **Write SRT** — concatenated entries are written to `<source_dir>/<stem>.srt` with UTF-8 encoding. Timestamps use `ms_to_time_string()` → `format_time()` to force `HH:MM:SS,mmm`.

Progress and errors come back to the UI through `Signal task_finished` carrying JSON `{"type": "log"|"ok"|"error"|"precent", "text": ...}`. `MainWindow.handle_task_result` routes them to the log panel.

## Layout

```
app.py                    Single-file app: helpers, TaskThread (QThread), MainWindow (QMainWindow), __main__
cfg/__init__.py           Paths (ROOT_DIR, TEMP_DIR, LOGS_DIR), logger, ffmpeg PATH injection, prompt loader
cfg/dark/__init__.py      Empty package marker
cfg/dark/darkstyle_rc.py  Compiled Qt resource (QDarkStyle icons) — generated, do not hand-edit
cfg/dark/palette.py       QDarkStyle palette definition
static/prompt.txt         Prompt sent to Gemini (Chinese); output contract: <audio_text> tags in order
static/style.qss          Qt stylesheet (single-line blob + a couple of QAbstractSpinBox overrides)
static/icon.ico           Window icon
static/cfg.json           User-cached UI state (api key, proxy, last opendir) — gitignored
ffmpeg/ffmpeg.txt         Placeholder; Windows builds drop ffmpeg.exe/ffprobe.exe beside it
requirements.txt          Python deps (UTF-16 LE with BOM — see "Quirks")
logs/                     Daily log files YYYYMMDD.log (gitignored)
tmp/                      Working WAVs from ffmpeg + VAD slicing (gitignored)
```

Runtime directories `logs/` and `tmp/` are created on first import of `cfg` (`Path.mkdir(parents=True, exist_ok=True)`).

## Configuration surface

- **API keys**: comma-separated list in the UI's password field; kept in `static/cfg.json` under `api_key_gemini`.
- **Model**: combo box with `gemini-2.0-flash-exp` and `gemini-1.5-flash`; persisted as `models_gemini`.
- **HTTP proxy**: set in the UI; written to `os.environ['http_proxy']` and `['https_proxy']` before starting the task. Also persisted as `proxy`.
- **Safety**: all four `HarmCategory` thresholds are set to `BLOCK_NONE` (see `safetySettings` at the top of `app.py`) — don't tighten these without discussing, the app relies on permissive transcription.
- **Prompt**: `static/prompt.txt` is loaded once at import time into `cfg.prompt_gemini`. **The response contract (one `<audio_text>` tag per input segment, in order) is load-bearing** — the parser in `_exec` will silently drop misaligned output. If you edit the prompt, preserve the tag shape.
- **VAD parameters** (`cut_audio` → `vad_p`): `threshold=0.5`, `neg_threshold=0.35`, `min_silence_duration_ms=250`, `speech_pad_ms=200`. These directly determine segment boundaries and the final subtitle timing.

## Conventions

- **Language**: all UI strings, log messages, and comments are Simplified Chinese. Match that when adding new user-facing text; keep Python identifiers in English.
- **Single-file UI**: everything Qt-related lives in `app.py`. Don't split into packages without a good reason — the project is intentionally small.
- **Paths**: build paths from `cfg.ROOT_DIR`, `cfg.TEMP_DIR`, `cfg.LOGS_DIR`; use `Path(...).as_posix()` (the codebase does this consistently, including on Windows).
- **Subprocess**: on Windows, suppress the console window with `creationflags=subprocess.CREATE_NO_WINDOW`; the codebase uses the pattern `creationflags=0 if sys.platform != 'win32' else subprocess.CREATE_NO_WINDOW`.
- **Logging**: use `cfg.logger` (name `VideoTrans`). File handler at INFO → `logs/YYYYMMDD.log`; stderr handler at WARNING. Uncaught exceptions already route through `sys.excepthook`.
- **Thread ↔ UI communication**: never touch widgets from `TaskThread`; emit `task_finished` with a JSON payload and let `handle_task_result` update the UI.
- **Error surfacing**: when transcription fails for a file, write the error text to `<file>-error.txt` next to the source and emit `{"type": "error"}`.

## Development workflow

```bash
python3 -m venv venv
. venv/bin/activate        # Windows: .\venv\Scripts\activate
pip install -r requirements.txt
python3 app.py
```

Requires Python 3.10+ and `ffmpeg`/`ffprobe` on `PATH` (or placed in `./ffmpeg/`, which `cfg/__init__.py` prepends to `PATH`).

There is **no test suite, no formatter config, no CI**. Don't invent commands like "run the tests" — manual smoke test is: launch the app, pick a short audio file, enter a Gemini key, confirm a `.srt` appears next to the input.

Network: Gemini is not reachable from mainland China without a proxy; the README documents a `grpc.http_proxy` monkeypatch in `google/ai/generativelanguage_v1beta/.../grpc_asyncio.py` that some users apply manually. Don't replicate that patch into this repo — it belongs in the user's site-packages.

## Quirks and known issues

- **`requirements.txt` is UTF-16 LE with a BOM.** It renders as garbled bytes in most editors, but `pip install -r` handles it. If you rewrite it, keep it UTF-16 to avoid breaking Windows users' existing setups — or convert to UTF-8 and verify on a fresh Windows venv.
- **`app.py:241` has a typo**: `e.__class__name` should be `e.__class__.__name__`. This path only runs inside the catch-all `except Exception`, so it turns unknown errors into a secondary `AttributeError`. Safe to fix when touching that block.
- **`cfg/dark/darkstyle_rc.py` is generated** from QDarkStyleSheet resources. Regenerate with `pyside6-rcc`, don't edit by hand.
- **Silent drop on short responses**: in `_exec`, if Gemini returns fewer `<audio_text>` tags than segments in the batch, the trailing segments are simply skipped (`if j < len(m)`). There's no retry. Keep this in mind when debugging missing subtitles.
- **Stop button**: `stop()` only flips `self.is_running = False`, which is never read inside `run()`. The thread finishes the current file before actually exiting. Don't rely on immediate cancellation.

## Git / branch policy for this workspace

- Develop on the branch assigned by the task harness (currently `claude/add-claude-documentation-boYFo`).
- Push with `git push -u origin <branch>`; retry network failures up to 4× with exponential backoff.
- Do **not** open pull requests unless the user asks.
- Do **not** commit `static/cfg.json`, `logs/`, `tmp/`, `build/`, `dist/`, `runtime/`, `__pycache__/`, or `*.exe`/`*.spec`/`*.bat` — all are in `.gitignore`.
