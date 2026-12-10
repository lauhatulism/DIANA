# Assistant Companion Local LLM: Master Blueprint Prompts

> - **Blueprint version:** `v1.4.0`, 10 December 2026.
> - **Measured reference hardware:** Windows 11, NVIDIA RTX 5060 Ti (16 GB VRAM), 16 GB system RAM, NVMe SSD.
> - **Check before you install:** `llama.cpp` releases and Hugging Face models change very quickly, so verify the latest repo links and build versions before running the installation.

This blueprint is written for **any AI coding or computer agent that can run shell commands and edit files on Windows**, for example Claude Code, Grok Bot, Antigravity, Hermes Agent, Cursor, or Codex. It contains **three main prompts**. Paste them in order into a **fresh session** of your AI agent. Together they build a local AI companion system that is secure, clean, and ready to publish:

1. **Prompt 1, Stage 1: The Brain:** `llama.cpp` Vulkan, `Qwen4-35B-A3B` MoE (plus optional presets for three other models), Open WebUI, strict `.env` and `.gitignore`, SQLite WAL memory, Nightly Dream, and Proactive Spark.
2. **Prompt 2, Stage 2: The Hands:** PC agent tools, a PDF generator (`reportlab`), an anti-hallucination ground-truth verifier, optional browser and WhatsApp Web control with an honest risk warning, procedural skills (`RinDig/icm-architect`, MIT license), measurable goals, a Telegram bridge, unit tests, plus `README.md`, `LICENSE`, credits, and troubleshooting.
3. **Prompt 3, Stage 3: Eyes and Senses:** multimodal vision (`mmproj-BF16.gguf` on CPU/RAM to save VRAM), four PC condition sensors that are **opt-in and 100% local**, and a final end-to-end verification.

> [!CAUTION]
> **Read these security and risk warnings before installing:**
> - **Never store API keys or tokens in code or `.bat` files.** Use a `.env` file that is blocked by `.gitignore`, and always rotate keys that were ever stored in plain text.
> - **The default model is the official Unsloth version.** The abliterated (uncensored) alternative carries a higher risk. **Combining a model, shell access, and browser or WhatsApp control is high risk.** Always restrict `run_shell` to a specific workspace folder, keep the hard two-step confirmation for external actions, and disable tools you do not need.
> - **WhatsApp ToS risk:** Automating WhatsApp Web (through Playwright or a third-party bridge) **can still violate the WhatsApp Terms of Service and may lead to account restrictions or bans.** The WhatsApp Web module is optional and disabled by default. Use a test number if you still want to try it.
> - **100% local AI brain:** LLM inference runs only on the local `llama.cpp` on your PC. There is no cloud LLM provider. Optional features that need internet: the web tools `search_web` and `read_webpage` (`ENABLE_WEB_TOOLS=false`), WhatsApp Web (`ENABLE_WA_TOOLS=false`), and the Telegram bridge (optional, runs only if `TELEGRAM_BOT_TOKEN` is set).
> - **PC sensor privacy:** The four PC condition sensors (active window, chat rhythm, voice WPM, screen time) do local monitoring and are opt-in. All data stays on the local PC and is never sent out.

---

## PART 1: Stage 1, The Brain (LLM Engine, `.env` and `.gitignore` Security, Open WebUI, and Memory)

Copy everything inside the box below and send it to your AI agent as **Prompt 1**:

```text
You are a Senior Local-AI Systems Engineer. I am working on Windows and want to build a Local AI Companion system (default name: Diana, which can be changed via `.env`) from scratch. We will work in stages. In STAGE 1, focus fully on THE BRAIN (secret security, LLM server, Open WebUI, and the long-term memory engine).

Do the following steps in order and verify each step before moving on:

1. HARDWARE AUDIT, FOLDER STRUCTURE, & SECRET SECURITY (MUST BE FIRST)
- Check my PC specs (GPU VRAM via `nvidia-smi`, System RAM, and free disk space). Adjust parameters if VRAM/RAM differs from the reference 16 GB VRAM / 16 GB RAM.
- Create a clean working folder structure on a drive with plenty of free space (e.g. `D:\LocalAI\`):
  - `local_ai\` (scripts, config, `llama-cpp`, `open-webui-venv`, `open-webui-data`, `tests`)
  - `model_ai\` (GGUF files)
  - `agent_workspace\` (`skills`, `learning_memory`, work output)
- Never hardcode API keys, bot tokens, or personal absolute paths in `.py` or `.bat` scripts.
- Create `.env.example` (placeholders: `LOCAL_LLAMA_API_KEY`, `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `USER_NAME`, `AGENT_NAME`, `ENABLE_WEB_TOOLS=false`, `ENABLE_SHELL=false`, `ENABLE_PC_SENSORS=false`, `ENABLE_WA_TOOLS=false`) and create a local `.env` from that template.
- Create a strict `.gitignore` that blocks the entries below (`!.env.example` is an exception that keeps the template tracked):
  `.env`, `.env.*`, `!.env.example`, `.telegram.env`, `.webui_secret_key`, `*.db`, `*.db-wal`, `*.db-shm`, `*.sqlite`, `*.gguf`, `*.log`, `open-webui-data/`, `open-webui-venv/`, `llama-cpp/`, `agent_workspace/learning_memory/`, `chrome-agent-profile/`, `*_state.json`, `organize_history.json`, `__pycache__/`.
  (Important: `chrome-agent-profile/` stores browser/WA login sessions & cookies, so it must never enter Git.)

2. INSTALL THE LATEST LLAMA.CPP (WINDOWS VULKAN X64)
- Check the latest `ggml-org/llama.cpp` release on GitHub for the Windows Vulkan x64 asset (`win-vulkan-x64.zip`). Reference build, verified on 9 Dec 2026: `b13065` (minimum `>= b12971` for `qwen4_moe` and `--fit` support). Verify the latest asset name before downloading.
- Extract to `local_ai\llama-cpp\` and make sure `llama-server.exe --version` runs normally.

3. DOWNLOAD THE MAIN MODEL (MOE FOR 16 GB VRAM)
- Default model: the official `unsloth/Qwen4-35B-A3B-GGUF`, variant `UD-IQ2_XS` in the `UD-IQ2_XS/` subfolder. This variant consists of 2 shards: `UD-IQ2_XS/Qwen4-35B-A3B-UD-IQ2_XS-00001-of-00002.gguf` (~12.06 GiB core weights) + `UD-IQ2_XS/Qwen4-35B-A3B-UD-IQ2_XS-00002-of-00002.gguf` (~10.73 GiB, contains only the Engram/PLE table `per_layer_token_embd`). Download both shards.
- Optional alternative: the abliterated (uncensored) version `SC117/Qwen4-35B-A3B-abliterated-UD-GGUF` (`UD-IQ2_XS`, also 2 shards in the `UD-IQ2_XS/` subfolder: `Qwen4-35B-A3B-abliterated-UD-IQ2_XS-00001-of-00002.gguf` + `Qwen4-35B-A3B-abliterated-UD-IQ2_XS-00002-of-00002.gguf`, same sizes). Only if I explicitly ask for it. Verify file names, sizes & link availability before downloading.
- Download with `curl.exe -L -C - --speed-limit 10000 --speed-time 25 --retry 5` so the download resumes after connection drops.

4. CONFIGURE `models.ini` (ANTI-OOM & ANTI-LOOP)
- Create `local_ai\models.ini` in Router Mode (`--models-max 1`, so automatic model swapping saves VRAM):
  - `[*]` section: set `parallel = 1`, `flash-attn = on`, `cache-type-k = q4_0`, `cache-type-v = q4_0`, `batch-size = 256`, `ubatch-size = 128`. Do NOT put `n-gpu-layers = 99` in `[*]` so that `--fit on` for Qwen4 is not overridden.
  - `[Qwen4-35B-A3B]` section: point `model` to the first shard, `UD-IQ2_XS/Qwen4-35B-A3B-UD-IQ2_XS-00001-of-00002.gguf`. The second shard (the Engram table) must be in the same folder. If you use the SC117 alternative, its file names start with `Qwen4-35B-A3B-abliterated-`. Always set `override-tensor = per_layer_token_embd=CPU`, so the ~10.73 GiB Engram table is memory-mapped on CPU/SSD and does not fill VRAM. Also set `fit = on`, `fit-target = 1536`, `ctx-size = 65536`, `jinja = true`, `temp = 0.7`, `top-p = 0.95`, `top-k = 20`, `min-p = 0.0`, and `repeat-penalty = 1.05`.
  - Prepare example configurations for companion models in `models.example.ini`: for example `Gemma-4-26B-A4B` with `repeat-penalty = 1.1` and `min-p = 0.05`; `Qwen3.8-27B` with `ctx-size = 32768` and a `q4_0` KV cache; and `Omega-24B` with `ctx-size = 20480` and a `q5_1` KV cache, so it does not run out of memory (OOM) the way `q8_0` does at 24K.

5. INSTALL OPEN WEBUI & THE AGENT PRESET
- Create a Python 3.11 venv (`local_ai\open-webui-venv`) using `uv` and install `open-webui`.
- Connect Open WebUI to `http://127.0.0.1:8080/v1` with the key from `.env`. This is the only model backend: local `llama.cpp`. Do not add connections to cloud LLM providers.
- Create the preset `qwen4-35b-agent` (`🚀 Qwen4-35B-A3B (Local Brain • MoE Agent)`) in `webui.db`:
  - Set `params.function_calling = "native"`.
  - Set `meta.capabilities.builtin_tools = false` (REQUIRED so Open WebUI's built-in tools do not conflict with the PC tools in Stage 2).
  - Create the file `prompts\persona-template.md` as an empty template so users can fill in their own AI character.

6. BUILD THE MEMORY & REFLECTION BRAIN (`diana_state.db`)
- Create a unified SQLite WAL database (`local_ai\diana_state_db.py` -> `diana_state.db`, `busy_timeout=5000`) with the tables: `memory`, `corrections`, `claims`, `observations`, `observations_daily`, `hypotheses`, `goals`, `skills`, `skill_runs`, `events` (SHA-256 hash chain), and `policy_config`.
- Hot-path optimizations: cache `init_db` per process, use batch transactions for memory upserts, and hash-check before writing profile files (measured ~5-10 ms on the reference RTX 5060 Ti / NVMe SSD).
- Create `diana_boot_check.py`, `memory_reflection_engine.py`, `diana_dream.py` (Nightly Dream at 02:00 with Beta confidence and at most 2 idle questions per day), `diana_proactive_spark.py` (optional proactive greeting after 20 or more minutes idle, with quiet hours 00:30-06:30), and `diana_filter_function.py` for Open WebUI.
- Create `start-ai.bat` and `stop-ai.bat` that read all keys from `.env`.

7. STAGE 1 VERIFICATION (MUST PASS BEFORE FINISHING)
- Start `llama-server` on port 8080 and check `/v1/models`. Send `Qwen4-35B-A3B` a test chat in the user's language and a JSON `tool_calls` test. Report the speed (`tok/s`) and the VRAM usage from `nvidia-smi`. Make sure no API key is hardcoded anywhere in the `local_ai` folder.
```

---

## PART 2: Stage 2, The Hands (PC Tools, Verifier, Optional Browser and WhatsApp, Skills, Goals, Telegram, and Public Docs)

After Stage 1 passes its tests, send the text below as **Prompt 2**:

```text
Stage 1 (The Brain) is running. Now continue to STAGE 2: THE HANDS, so the AI can do real work on the Windows PC in a verified and secure way, with documentation that is ready for a public repo.

Build and verify all of the following components:

1. ANTI-HALLUCINATION GROUND-TRUTH VERIFIER (`diana_types.py` & `diana_verify.py`)
- Create a `ToolResult` dataclass so every tool action records its factual claims to the `claims` table in `diana_state.db`.
- Implement 12 deterministic verifiers: `path_exists`, `deleted_file`, `file_contains`, `wrote_n_chars`, `organized`, `url_reachable`, `web_quote`, `process_running`, `time_stated`, `memory_saved`, `wa_draft`, `wa_sent` (must check `sent_confirmed=True` or a match in the `events` audit log).
- Connect it to `diana_filter_function.py` (`outlet`) and `memory_reflection_engine.py` so claims without real evidence on disk are corrected automatically.

2. PC AGENT TOOLS & FORMAL PDF (`pc_agent_tools.py`)
- Install `reportlab` and `playwright` into `open-webui-venv` via `uv pip`.
- Create `pc_agent_tools.py` and sync it to `webui.db` (update `tool` and `tool_history`, set `toolIds: ["pc_agent_tools"]` on the `qwen4-35b-agent` preset).
- Provide a complete set of tools:
  - File & Workspace (sandboxed to `WORKSPACE_DIR` by default): `list_files`, `read_file`, `write_file`, `search_files`, `auto_organize_downloads`.
  - Web & Research (optional, needs internet, disabled by default with `ENABLE_WEB_TOOLS=false` in `.env`): `search_web`, `read_webpage`.
  - Formal PDF documents: `create_pdf` based on `reportlab` (clean A4 layout, `%EOF` validation).
  - Restricted shell: `run_shell` with a strict `BLOCKED_PATTERNS` list (block `iex`, `Invoke-Expression`, `-EncodedCommand`, `Start-Process`, and destructive commands), plus the option to disable `run_shell` completely via the `ENABLE_SHELL` flag in `.env`.

3. OPTIONAL BROWSER CONTROLLER & WHATSAPP WEB (`browser_agent_engine.py`)
- Connect local Google Chrome through Playwright CDP on the dedicated port `9225` (avoid 9222), with a persistent profile in `local_ai\chrome-agent-profile` (already gitignored), and a dedicated single-worker `ThreadPoolExecutor` so it is safe in asyncio.
- Do NOT add automation-hiding tricks or claim that WA automation is "100% safe from bans".
- Make the WhatsApp Web feature **optional (`ENABLE_WA_TOOLS=false` by default in `.env.example`)**, with an honest WhatsApp ToS risk note. If the user enables it, expose `wa_status` (check the QR canvas `width > 50`), `wa_list_chats`, `wa_read_messages`, `wa_search_messages`, `wa_draft_message`, and `wa_confirm_send`, with a **hard two-step confirmation gate in Python** and a safety delay.

4. PROCEDURAL SKILLS, ICM-ARCHITECT (MIT), & MEASURABLE GOALS (`diana_skills.py` & `diana_goals.py`)
- Create `diana_skills.py` to read `agent_workspace\skills\<name>\SKILL.md` (YAML frontmatter: `name`, `description`, `trigger` ID+EN, `status: active`), retrieval via a neural embedder, and auto-demote to `suspect` after 2 consecutive failures.
- Install the local example skill `rapikan-downloads` (use `Path.home() / "Downloads"`, not a hardcoded path).
- For `icm-architect` by RinDig (`https://github.com/RinDig/icm-architect`, MIT license verified on 9 Dec 2026): download `SKILL.md` directly from upstream during setup, or include RinDig's credit and MIT license explicitly. Do not claim it as your own work.
- Create `diana_goals.py` with a deterministic Criteria DSL (`file_exists`, `file_contains`, `count_rows`, `verified_facts` per `goal_id`, `sources_distinct`, `url_reachable`, `process_running`), a budget limit, and auto-stop if `fail_streak >= 3`.

5. TELEGRAM REMOTE BRIDGE (`telegram_agent.py`)
- Create an optional Telegram bot that reads `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` from `.env`. It supports local voice note transcription via Faster-Whisper, the commands `/condition` (reports the user's current PC state), `/wa`, `/goal`, `/spark`, and a nightly rest reminder. This bridge is optional and needs internet. The bot must not run if `TELEGRAM_BOT_TOKEN` is empty. If `ENABLE_WA_TOOLS=false`, the `/wa` command is also disabled.

6. PUBLIC REPO DOCUMENTATION (`README.md`, `LICENSE`, CREDITS, & TROUBLESHOOTING)
- Create `LICENSE` (MIT) and a complete `README.md` containing:
  - A short description (Local Personal AI Companion Runtime for Windows, bring-your-own persona).
  - A statement that LLM inference is 100% local/offline through `llama.cpp`, while the web tools and Telegram Bridge are optional and need internet.
  - Hardware requirements (Windows, GPU 16 GB VRAM, 16 GB RAM, NVMe SSD) and how to install.
  - **An Honest Risk Warning section** (the official Unsloth default model; the higher-risk abliterated/uncensored alternative; shell and browser/WhatsApp Web automation, including the WhatsApp ToS ban risk; and the optional nature of the PC sensors).
  - **Credits / Attribution** (`llama.cpp`, Open WebUI, Qwen, Unsloth (default model), SC117 (abliterated alternative), `reportlab`, Playwright, `RinDig/icm-architect`).
  - **A Real Troubleshooting section:**
    - Omega 24B full context / OOM → use `ctx-size = 20480` + `q5_1` KV cache (not `q8_0` at 24K).
    - Vulkan `ErrorDeviceLost` on a 16 GB GPU → use `q4_0` KV cache, `batch-size = 256`, `ubatch-size = 128`, `fit = on`, and `mmproj-offload = false`.
    - Conflict with Open WebUI built-in tools → `builtin_tools = false` is required, and select the Agent preset (not the raw model).

7. STAGE 2 VERIFICATION (MUST PASS)
- Create a unit and invariant test suite in `local_ai\tests\test_diana_core.py` (minimum 9 tests: DB WAL, anti-hallucination verifier, skill retrieval ID/EN, 2x fail -> suspect, dream confidence, goal criteria DSL, shell security filter, valid `create_pdf`, and an automatic anti-secret and anti-hardcoded-path scanner).
- Run the whole test suite until 100% PASS, plus 1 real `create_pdf` test and (if `ENABLE_WEB_TOOLS=true`) 1 real `read_webpage` test through `Qwen4-35B-A3B`.
```

---

## PART 3: Stage 3, Eyes and Senses (Multimodal Vision and 4 Opt-In PC Sensors)

After Stage 2 passes its tests, send the text below as **Prompt 3**:

```text
Stage 1 (The Brain) and Stage 2 (The Hands) have passed their tests. Now continue to STAGE 3 (FINAL): EYES & SENSES, so the AI can see images/screenshots locally and (optionally) have 4 PC context sensors without extra hardware.

Do and verify all of the following steps:

1. INSTALL VISUAL EYES (`mmproj-BF16.gguf` FOR QWEN4-35B-A3B)
- Verify the link and download `mmproj-BF16.gguf` (~861 MiB) from the default model repo, `https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/resolve/main/mmproj-BF16.gguf`, into the model folder `UD-IQ2_XS\`. If using the SC117 alternative, take `mmproj-BF16.gguf` from that SC117 repo.
- Edit `local_ai\models.ini` in the `[Qwen4-35B-A3B]` section:
  - Add `mmproj = <full_path>\mmproj-BF16.gguf`.
  - Set `mmproj-offload = false` so the vision encoder does not add load to the 16 GB GPU VRAM. This means 0 MB extra VRAM, but the encoder moves to the CPU and uses ~0.9-1.2 GB of system RAM, so it is not "free". Keep monitoring available system RAM (16 GB on the reference machine).
  - Keep `fit = on`, `fit-target = 1536`, and `override-tensor = per_layer_token_embd=CPU`.
- In `webui.db`, set `meta.capabilities.vision = true` for the `qwen4-35b-agent` preset (still keep `builtin_tools = false`).

2. INSTALL THE 4 SENSES / PC CONDITION SENSORS (OPTIONAL, OPT-IN, AND 100% LOCAL) (`diana_sense.py`)
- Use the neutral file name **`agent_workspace\learning_memory\user_live_sense.json`** (do not use personal names) and respect the `ENABLE_PC_SENSORS` flag in `.env`. All sensors can be disabled completely, and all data is stored only locally on the PC.
- Implement 4 lightweight sensors (measured ~11 ms latency & 0 MB VRAM on the reference Windows RTX 5060 Ti 16 GB):
  1. **Windows PC Telemetry:** Detect the active window and running applications using native 64-bit Win32 `ctypes` (`wintypes.HWND/HANDLE/DWORD`), with a `CreateToolhelp32Snapshot` fallback.
  2. **Chat Rhythm Analyzer:** Analyze reply rhythm, message length, and gaps between chat turns.
  3. **Voice Micro-Signal:** Get WPM and pause/silence ratio metrics from Faster-Whisper (Open WebUI audio & Telegram voice notes).
  4. **Circadian & Fatigue Context:** Combine local time and active screen duration into the SQLite `observations` table, connected to `diana_filter_function.py`, `telegram_agent.py` (`/condition`), and the `sense_current_state` tool.

3. FINAL END-TO-END VERIFICATION (MUST PASS 100%)
- Restart `llama-server.exe` with the latest `models.ini`.
- Create a test PNG image using Pillow (a red circle, a blue square, and the text `"HELLO DIANA 2026"`), send it as a base64 `image_url` to `http://127.0.0.1:8080/v1/chat/completions` (`model: Qwen4-35B-A3B`), and make sure the model reads the shapes, colors, and text accurately.
- Report VRAM usage (`nvidia-smi`), System RAM usage, and `pred_tps` speed.
- Run one sensor test, `sense_current_state` (with `ENABLE_PC_SENSORS=true`), and make sure it returns the active PC status without errors.
- Rerun the anti-secret scanner and `tests/test_diana_core.py`, then give a final summary of how to use the system day to day via `start-ai.bat`.
```
