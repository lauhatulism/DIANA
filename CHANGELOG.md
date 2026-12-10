# Changelog

All notable changes to this blueprint are listed here. The history before the first public edit is reconstructed from the author's local backup files (the Indonesian v1.1 source, the v1.2 and v1.3 backups, and the v1.4 English file). Only differences that are visible in those files are listed.

## [1.4.0] - 2026-12-10

### Changed
- Project renamed to "DIANA". The explanation under the title now reads "Digital Intelegence Assistant and Nurturer Ally".
- Project renamed to "Assistant Companion Local LLM".
- Writing pass on `README.md` and `BLUEPRINT.md`: grammar, shorter sentences, consistent stage names ("Stage 1: The Brain", "Stage 2: The Hands", "Stage 3: Eyes and Senses"), no stray Markdown emphasis. No model name, number, parameter, flag, or path was changed in that pass.
- `README.md`: "Versions and links" now reports which details were checked on 10 December 2026 and which were not.
- `README.md`: the first risk bullet is split into "Model choice" and "Model plus shell plus automation". No warning text was removed.

### Added
- `SKILL.md`: instructions for an AI agent that is given this repository.
- `CHANGELOG.md`, `CITATION.cff`, and `.gitignore`.
- `README.md`: an author's note, in the same style as the one in the ARDAN repository.
- `BLUEPRINT.md`: the Telegram command `/kondisi` is renamed to `/condition`.
- `BLUEPRINT.md`: the vision test image text `"HALO DIANA 2026"` is now `"HELLO DIANA 2026"`.

### Fixed
- `BLUEPRINT.md`: the Engram table size is now written `~10.73 GiB` everywhere (one step said `~10.7 GB`).

## [1.4] - 2026-12-09

### Changed
- Blueprint translated from Indonesian to English.
- Made agent-agnostic: written for any AI agent that can run shell commands and edit files on Windows, instead of for Antigravity only.
- Part and prompt names changed to "Stage 1, The Brain", "Stage 2, The Hands", and "Stage 3, Eyes and Senses".
- The Open WebUI preset display name is now `🚀 Qwen4-35B-A3B (Local Brain • MoE Agent)` (it was `Otak Lokal` in v1.3).
- `README.md` is in English and lists the supported agents.

## [1.3] - 2026-12-09

### Changed
- The default model is now the official `unsloth/Qwen4-35B-A3B-GGUF` (`UD-IQ2_XS`). The abliterated (uncensored) `SC117/Qwen4-35B-A3B-abliterated-UD-GGUF` is an optional alternative, used only on explicit request.
- The two shard file names for each model are now spelled out, and the second shard (the Engram table) must sit in the same folder as the first.
- `mmproj-BF16.gguf` is taken from the Unsloth repo by default, and from the SC117 repo when the SC117 model is used.
- Risk wording rewritten around the new default model.
- `README.md`: credits list Unsloth (default) and SC117 (optional alternative). The "Versions and links" text says the model file names, sizes, and `mmproj` files were checked against Hugging Face on 9 December 2026.

## [1.2] - 2026-12-09

### Added
- Statement that LLM inference is 100% local through `llama.cpp`, with web tools and the Telegram bridge as optional internet features.
- Rule that Open WebUI connects only to the local `llama.cpp` server and not to any cloud LLM provider.
- `ENABLE_WEB_TOOLS=false` and `ENABLE_SHELL=false` in `.env.example`. `run_shell` can be turned off completely with `ENABLE_SHELL`.
- The Telegram bridge must not run when `TELEGRAM_BOT_TOKEN` is empty.

### Changed
- Removed `OPENROUTER_API_KEY` and `GEMINI_API_KEY` from the `.env.example` placeholders.
- Web tools are optional and off by default.
- Test suite minimum raised from 8 to 9 tests. The real `read_webpage` test now runs only when `ENABLE_WEB_TOOLS=true`.
- Em dashes replaced with commas or hyphens.

## [1.1] - 2026-12-09

### Added
- Earliest version available in the backups: three copy-paste prompts in Indonesian for building a local AI companion on Windows with Antigravity.
