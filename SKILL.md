---
name: mini-brain-toolkit
description: Create or check a mini-brain, long-term project memory for AI coding agents, curated as Markdown in a git repo beside your codebase.
argument-hint: create | check
disable-model-invocation: true
---

# Mini-Brain Toolkit: Skill

Read the procedure for the command the user asked for, and follow it:

| Command | Procedure |
|---|---|
| `create` | `MBT_CREATE_BRAIN.md` |
| `check` | `MBT_CHECK_BRAIN.md` |

If the user named neither, ask which to run.

Resolve `MBT_PATTERN.md`, `MBT_LOBES.md`, `MBT_CREATE_BRAIN.md`, `MBT_CHECK_BRAIN.md` and every `templates/` path against the directory that holds this file. Every other path names a file in the brain or project the procedure is working on.

Never write to a file under the directory that holds this file.
