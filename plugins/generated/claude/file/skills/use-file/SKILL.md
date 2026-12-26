---
name: use-file
description: Use the File plugin when the task needs File tools or workflows.
---

# File

Connect File to ChatGPT, Claude, Cursor, and other MCP clients through JoAi's hosted MCP app server.

If a specific task was given, identify the relevant MCP tool and call it immediately — no preamble.

If invoked with no task, list the available actions concisely so the user can pick one.

Never ask "what would you like to do?" — either act on the task or show the menu.

## Example Prompts

- List the File tools available in this app.
- Explain what setup or authentication File needs before I run an action.
- Use File to help me with the task I describe next.

## Tools

- `file-convert-to-pdf` (prompt) — Convert a JPG or PNG image file to PDF format.

## Usage Notes

- Every listed action becomes an MCP tool when the app server is connected.
- Prefer the generated provider plugin when one is available, and fall back to the raw MCP URL otherwise.

## Auth Notes

- Some actions require provider credentials or OAuth on first use.
