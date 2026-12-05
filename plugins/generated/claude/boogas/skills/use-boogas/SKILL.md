---
name: use-boogas
description: Use the Boogas JoAi app plugin when the task needs Boogas tools or workflows.
---

# Boogas

Connect Boogas to Claude, Cursor, and ChatGPT through JoAi's hosted MCP app server.

If a specific task was given, identify the relevant MCP tool and call it immediately — no preamble.

If invoked with no task, call the authenticate tool first (if present), then list the available actions concisely so the user can pick one.

Never ask "what would you like to do?" — either act on the task or show the menu.

## Example Prompts

- List the Boogas tools available in this app.
- Explain what setup or authentication Boogas needs before I run an action.
- Use Boogas to help me with the task I describe next.

## Action Inventory

- `boogas-competition-check` (state, compute, state, unmount) — Checks a message against the active Booga Town competition answer.
- `boogas-competition-import` (compute, compute, state) — Import the competition question bank as JSON into JoAi state.
- `boogas-competition-start` (compute, state, compute, state, mount) — Start the next unused Booga Town competition by name.

## Usage Notes

- Every listed action becomes an MCP tool when the app server is connected.
- Prefer the generated provider plugin when one is available, and fall back to the raw MCP URL otherwise.

## Auth Notes

- Some actions require provider credentials or OAuth on first use.
