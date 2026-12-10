---
name: diana
description: "Use when an AI agent is given the DIANA repository (Digital Intelegence Assistant and Nurturer Ally) and asked to build, continue, or check the local AI companion on Windows. Read README.md, then carry out the three prompts in BLUEPRINT.md in order, and stop after each stage until its verification passes."
version: 1.4.0
---

# DIANA skill

DIANA (Digital Intelegence Assistant and Nurturer Ally) is a prompt blueprint for building a local AI companion on Windows. This file tells an AI agent what to do when it is handed this repository. The repository holds the blueprint only. The runtime itself is built on the user's PC.

## When this applies

Use this skill when the user points you at this repository, or at `BLUEPRINT.md`, and asks you to build, continue, repair, or verify the local AI companion.

It applies only on Windows, and only if you can run shell commands and edit files on that PC. If you cannot, say so and stop. Do not pretend the build happened.

## First, read

1. Read `README.md` in full, including "Risks and warnings".
2. Read `BLUEPRINT.md` in full, including the caution block at the top.
3. Tell the user, in a few lines, what the three stages will do and which optional features stay off unless they ask for them.

## Then build, in order

The three prompts are the text blocks inside `BLUEPRINT.md`. Follow the prompt for the current stage as written. Do not summarize it, skip steps, or merge stages.

1. **Stage 1, The Brain.** Carry out the prompt under "PART 1". Stop when "STAGE 1 VERIFICATION" has been run. Report the result before going on.
2. **Stage 2, The Hands.** Start only after Stage 1 verification passed. Carry out the prompt under "PART 2". Stop when "STAGE 2 VERIFICATION" has been run, and report the result.
3. **Stage 3, Eyes and Senses.** Start only after Stage 2 verification passed. Carry out the prompt under "PART 3". Finish with the final end-to-end verification and a short summary of how to use the system with `start-ai.bat`.

If a verification fails, do not start the next stage. Say which check failed, what you observed, and what you would change. Ask before a risky fix.

If the user says a stage is already done, check that stage's verification yourself before you continue. Do not take "already done" on trust.

## Rules while building

- Follow the model names, file names, sizes, flags, and paths in the prompt. If a download link or build is missing or different, say so. Do not silently substitute another model or file.
- Keep secrets in `.env`, which `.gitignore` blocks. Never write API keys or tokens into `.py` or `.bat` files.
- Leave these off unless the user explicitly asks to turn them on: `ENABLE_WEB_TOOLS`, `ENABLE_SHELL`, `ENABLE_WA_TOOLS`, `ENABLE_PC_SENSORS`, and the Telegram bridge.
- Use the official Unsloth model by default. Use the abliterated SC117 model only if the user explicitly asks for it.
- Do not invent test results, speeds, or hardware numbers. Report what the checks actually printed.
- Ask before deleting files, overwriting an existing install, or changing something outside the working folder.
- If you know a step succeeded, say it succeeded. If you did not verify it, say it is not verified.

## What to report after each stage

- Which stage you ran.
- Which verification checks passed, failed, or were not run.
- Anything you changed that the prompt did not ask for.
- What the user needs to decide before the next stage.
