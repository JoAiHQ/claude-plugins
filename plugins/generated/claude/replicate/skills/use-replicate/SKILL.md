---
name: use-replicate
description: Use the Replicate plugin when the task needs Replicate tools or workflows.
---

# Replicate

Connect Replicate to ChatGPT, Claude, Cursor, and other MCP clients through JoAi's hosted MCP app server.

If a specific task was given, identify the relevant MCP tool and call it immediately — no preamble.

If invoked with no task, list the available actions concisely so the user can pick one.

Never ask "what would you like to do?" — either act on the task or show the menu.

## Example Prompts

- List the Replicate tools available in this app.
- Explain what setup or authentication Replicate needs before I run an action.
- Use Replicate to help me with the task I describe next.

## Tools

- `replicate-get-prediction` (collect) — Check the status and results of a Replicate prediction.
- `replicate-run-model` (collect) — Run any AI model on Replicate by providing the model version and input parameters.
- `replicate-search-models` (collect) — Search for AI models available on Replicate.

## Usage Notes

- Every listed action becomes an MCP tool when the app server is connected.
- Prefer the generated provider plugin when one is available, and fall back to the raw MCP URL otherwise.

## Auth Notes

- Some actions require provider credentials or OAuth on first use.
