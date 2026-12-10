# DIANA

**D**igital **I**ntelegence **A**ssistant and **N**urturer **A**lly is a prompt blueprint, written in English, for building a local AI companion on Windows with the help of an AI coding or computer agent. It is agent-agnostic: any AI agent that can run shell commands and edit files on Windows can follow it.

> **Author's note:** This isn't a perfect blueprint, nor some complete, detailed "Pro Max" whatever, but it will help you and ease your pain. I mean it. I really do. Just, you know... don't blame me. I'm just selling the knife. That's it.

The blueprint is three prompts. You paste them, one after another, into a fresh session of your AI agent. Together they set up a local LLM server (llama.cpp), a chat UI (Open WebUI), a memory and reflection layer, PC tools, optional integrations, and documentation for the runtime that your AI agent builds.

The companion has no fixed personality. You bring your own persona by filling in `prompts\persona-template.md`. The default companion name is "Diana", and you can change it through `.env`. Some file and database names in the prompts, such as `diana_state.db`, also keep the name "Diana".

This repository contains the blueprint, a `SKILL.md` for AI agents, and the supporting files (README, license, changelog, citation file). It does not contain the runtime code, which your AI agent builds on your PC.

If you are an AI agent and you were given this repository, start by reading [`SKILL.md`](SKILL.md). Follow it before you run any prompt. It tells you to read this README and `BLUEPRINT.md`, then carry out the three prompts in order, and to stop after each stage until that stage's verification passes.

## Files

- [`SKILL.md`](SKILL.md): instructions for an AI agent that is given this repository. It says to read the README, then carry out the three prompts in order.
- [`BLUEPRINT.md`](BLUEPRINT.md): the three prompts (English), version v1.4.0.
- [`LICENSE`](LICENSE): MIT.
- [`CHANGELOG.md`](CHANGELOG.md): version history.
- [`CITATION.cff`](CITATION.cff): how to cite this project.
- `.gitignore`: standard ignore rules for this repository.

## Supported agents

Any AI agent that can run shell commands and edit files on your Windows PC can follow the blueprint, for example:

- Claude Code
- Grok Bot
- Antigravity
- Hermes Agent
- Cursor
- Codex

Behavior differs between agents (some ask before running commands, some do not), so review what your agent does at each step.

## Offline by design

- **LLM inference is 100% local and offline.** The only model backend is llama.cpp running on your own PC. The blueprint does not use any cloud LLM provider.
- **Optional features that need internet:** the web tools (`search_web`, `read_webpage`, off by default with `ENABLE_WEB_TOOLS=false`), the Telegram bridge (optional), and WhatsApp Web (off by default with `ENABLE_WA_TOOLS=false`).
- Installation itself needs internet to download llama.cpp, the model files, and Python packages.

## Hardware reference

The blueprint was written and measured on this machine:

- Windows 11
- NVIDIA GeForce RTX 5060 Ti, 16 GB VRAM
- 16 GB system RAM
- NVMe SSD

If your hardware is different, Prompt 1 tells your AI agent to check your specs and adjust parameters. Performance numbers in the blueprint are measurements from this reference machine only.

## How to use the 3 prompts

If you are an AI agent, start from [`SKILL.md`](SKILL.md) instead of pasting the prompts yourself. The steps below are for a person who wants to paste the three prompts into an AI agent.

1. Open a new session of your AI agent on your Windows PC.
2. **Prompt 1, Stage 1: The Brain:** copy the text block under "PART 1" in `BLUEPRINT.md` and send it. It covers secret handling (`.env`, `.gitignore`), llama.cpp, the model download, `models.ini`, Open WebUI, and the memory database. Wait until the "STAGE 1 VERIFICATION" checks pass.
3. **Prompt 2, Stage 2: The Hands:** copy the block under "PART 2". It covers the ground-truth verifier, PC agent tools and PDF generation, the optional browser and WhatsApp Web controller, skills and goals, the optional Telegram bridge, and the runtime's own README, LICENSE, credits, and tests. Wait until the Stage 2 tests pass.
4. **Prompt 3, Stage 3: Eyes and Senses:** copy the block under "PART 3". It covers local vision through `mmproj`, the four optional PC sensors, and a final end-to-end check.

Run them in order. Do not start the next prompt before the previous stage's verification passes, and read what your AI agent changes before you accept it.

## Risks and warnings

Please read this before you run anything.

- **Model choice.** The default model in the blueprint is the official `unsloth/Qwen4-35B-A3B-GGUF` (UD-IQ2_XS). The abliterated (uncensored) `SC117` version is an optional alternative with higher risk, because it has fewer built-in refusals.
- **Model plus shell plus automation.** Any local model can produce harmful output, and the runtime can run shell commands and control a browser, so the model can act on that output through tools. The blueprint limits `run_shell` with a blocklist and lets you turn it off with `ENABLE_SHELL`. A blocklist can be bypassed, so keep shell access off unless you need it, keep it scoped to a workspace folder, and review actions before they run.
- **WhatsApp Terms of Service.** Automating WhatsApp Web, through Playwright or anything else, can violate WhatsApp's Terms of Service and can get your account restricted or banned. The WhatsApp module is off by default. If you try it, use a test number.
- **PC sensors.** The four PC sensors (active window, chat rhythm, voice WPM, screen time) are optional and opt-in (`ENABLE_PC_SENSORS=false` by default). They are designed to store data only on your local PC.
- **Never hardcode keys or tokens.** Keep API keys, the Telegram bot token, and similar secrets in `.env`, which is blocked by `.gitignore`. Never put them in `.py` or `.bat` files. If a key was ever stored in plain text, rotate it at the provider.
- **Browser profiles.** `chrome-agent-profile/` stores browser and WhatsApp login sessions and cookies. Never commit it to Git.
- **Not a person.** The companion is software running a language model. It is not a human, and it can be wrong.

## Versions and links

llama.cpp releases and Hugging Face model repositories change quickly. The model file names, sizes, and `mmproj` files for the Unsloth and SC117 Qwen4-35B-A3B GGUF repos in the blueprint were checked against the Hugging Face file listings on 9 December 2026, and again on 10 December 2026 (file names and sizes matched). Also on 10 December 2026, llama.cpp build `b13065` was confirmed to exist and to include a `win-vulkan-x64` asset, but it was no longer the newest build (the releases page listed `b13132` at the top). The `icm-architect` repository was confirmed to carry an MIT license (copyright holder listed as Jake Van Clief). The minimum build `b12971` for `qwen4_moe` and `--fit` support was **not independently verified**. Check each link, version, and license yourself before installing.

## Credits

- [llama.cpp](https://github.com/ggml-org/llama.cpp) for local LLM inference.
- [Open WebUI](https://github.com/open-webui/open-webui) for the chat interface.
- Qwen for the base models.
- [Unsloth](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) for the official Qwen4-35B-A3B GGUF (default model).
- [SC117](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF) for the abliterated Qwen4-35B-A3B GGUF (optional alternative).
- [reportlab](https://www.reportlab.com/) for PDF generation.
- [Playwright](https://playwright.dev/) for browser control.
- [RinDig/icm-architect](https://github.com/RinDig/icm-architect), MIT license, for the procedural skill referenced in Prompt 2. Download it from upstream and keep its credit and license.

## License

This repository is released under the [MIT License](LICENSE). Third-party projects listed above keep their own licenses.
