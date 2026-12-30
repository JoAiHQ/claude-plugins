---
name: use-laravel-forge
description: Use the Laravel Forge plugin when the task needs Laravel Forge tools or workflows.
---

# Laravel Forge

Connect Laravel Forge to ChatGPT, Claude, Cursor, and other MCP clients through JoAi's hosted MCP app server.

If a specific task was given, identify the relevant MCP tool and call it immediately — no preamble.

If invoked with no task, list the available actions concisely so the user can pick one.

Never ask "what would you like to do?" — either act on the task or show the menu.

## Example Prompts

- List the Laravel Forge tools available in this app.
- Explain what setup or authentication Laravel Forge needs before I run an action.
- Use Laravel Forge to help me with the task I describe next.

## Tools

- `laravel-forge-organization-list` (collect) — List organizations. Show all organizations the user has access to. Use it to manage Laravel Forge servers, sites, domains, certificates, databases, deployments, and teams from chat.
- `laravel-forge-server-get` (collect) — Get server. Show a specific server for the organization. Use it to manage Laravel Forge servers, sites, domains, certificates, databases, deployments, and teams from chat.
- `laravel-forge-server-list` (collect) — List servers. Show all servers for the organization. Use it to manage Laravel Forge servers, sites, domains, certificates, databases, deployments, and teams from chat.
- `laravel-forge-site-command-create` (collect) — Create command. Run a command on the site. Use it to manage Laravel Forge servers, sites, domains, certificates, databases, deployments, and teams from chat.
- `laravel-forge-site-command-list` (collect) — List commands. List all command runs for the site. Use it to manage Laravel Forge servers, sites, domains, certificates, databases, deployments, and teams from chat.
- `laravel-forge-site-command-output-get` (collect) — Get the output of a specific command run. Use it to manage Laravel Forge servers, sites, domains, certificates, databases, deployments, and teams from chat.
- `laravel-forge-site-deployment-create` (collect) — Create deployment. Trigger a new deployment for the site. Use it to manage Laravel Forge servers, sites, domains, certificates, databases, deployments, and teams from chat.
- `laravel-forge-site-deployment-list` (collect) — List deployments. Show all recent deployments for the site. Use it to manage Laravel Forge servers, sites, domains, certificates, databases, deployments, and teams from chat.
- `laravel-forge-site-deployment-log-get` (collect) — Get deployment output. Manage Laravel Forge infrastructure through the official Forge API. Use it to manage Laravel Forge servers, sites, domains, certificates, databases, deployments, and teams from chat.
- `laravel-forge-site-deployment-script-get` (collect) — Get deployment script. Manage Laravel Forge infrastructure through the official Forge API. Use it to manage Laravel Forge servers, sites, domains, certificates, databases, deployments, and teams from chat.
- `laravel-forge-site-deployment-status-get` (collect) — Get deployment status. Manage Laravel Forge infrastructure through the official Forge API. Use it to manage Laravel Forge servers, sites, domains, certificates, databases, deployments, and teams from chat.
- `laravel-forge-site-domain-certificate-list` (collect) — List all certificates configured for a given domain. Review SSL certificates, renewal states, and providers across your infrastructure. Use it to manage Laravel Forge servers, sites, domains, certificates, databases, deployments, and teams from chat.
- ...and 8 more actions exposed by the hosted MCP app server.

## Usage Notes

- Every listed action becomes an MCP tool when the app server is connected.
- Prefer the generated provider plugin when one is available, and fall back to the raw MCP URL otherwise.

## Auth Notes

- Some actions require provider credentials or OAuth on first use.
