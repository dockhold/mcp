# Dockhold for your AI coding tool

Put the project you are working on online without leaving your editor. Install once, sign in once in the browser, then say "put this online". Your AI tool deploys the current folder (or a GitHub repo) to [Dockhold](https://dockhold.eu) and reports a live HTTPS URL. It can also read status and logs, set variables, and resize apps and managed databases.

No token to copy. Sign-in happens through the browser, the same way as the [Dockhold CLI](https://github.com/dockhold/cli). Every client below except Claude Code shares the CLI's sign-in; Claude Code signs in on its own through `/mcp`.

- **Docs:** https://dockhold.eu/docs
- **Registry name:** [`eu.dockhold/dockhold`](https://registry.modelcontextprotocol.io/v0.1/servers?search=eu.dockhold)
- **Requirements:** Node.js 18.19 or newer (for `npx`)

## Install

Every install below except Claude Code starts the same local MCP server, `npx -y dockhold mcp`. It forwards each request to Dockhold with the sign-in the CLI stored on your machine. Nothing sensitive goes into your editor config.

### Claude Code

```
/plugin marketplace add dockhold/mcp
/plugin install dockhold@dockhold
```

This connects Claude Code to the Dockhold tools and installs a `deploy` skill (invoked as `/dockhold:deploy`, or picked up on its own when you ask to put the project online) that knows the whole flow: preflight, sign-in, deploy, and what to do when a build fails.

The plugin connects Claude Code to the remote server at `https://api.dockhold.eu/mcp`, so nothing runs on your machine for the tools. The first time a tool needs your account, run `/mcp`, pick `dockhold`, and sign in in the browser. The deploy skill still uploads folders with the CLI, at a fixed version (`npx dockhold@0.2.6 deploy`), which has its own browser sign-in.

### Cursor

[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=dockhold&config=eyJjb21tYW5kIjoibnB4IiwiYXJncyI6WyIteSIsImRvY2tob2xkIiwibWNwIl0sImVudiI6eyJET0NLSE9MRF9SRUYiOiJjdXJzb3IifX0=)

The button opens this link in Cursor:

```
cursor://anysphere.cursor-deeplink/mcp/install?name=dockhold&config=eyJjb21tYW5kIjoibnB4IiwiYXJncyI6WyIteSIsImRvY2tob2xkIiwibWNwIl0sImVudiI6eyJET0NLSE9MRF9SRUYiOiJjdXJzb3IifX0=
```

Or add it by hand to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "dockhold": {
      "command": "npx",
      "args": ["-y", "dockhold", "mcp"],
      "env": { "DOCKHOLD_REF": "cursor" }
    }
  }
}
```

This repo is also an [Agent Plugin](https://agent-plugins.org) (`plugin.json` and `mcp.json` at the root), so Cursor can install it from its plugin browser once it is listed there: open **Customize** in the sidebar, search for Dockhold, and choose **Install**.

### VS Code

```sh
code --add-mcp '{"name":"dockhold","command":"npx","args":["-y","dockhold","mcp"],"env":{"DOCKHOLD_REF":"vscode"}}'
```

### Gemini CLI

```sh
gemini extensions install https://github.com/dockhold/mcp
```

This repo is also a Gemini CLI extension (`gemini-extension.json` at the root), so the install adds the MCP server and the same `deploy` skill.

### Cline

Ask Cline to "install the MCP server from https://github.com/dockhold/mcp". It follows [`llms-install.md`](llms-install.md): one settings entry, no token, then a browser sign-in. To do it by hand, add the entry below to `cline_mcp_settings.json` with `"env": { "DOCKHOLD_REF": "cline" }`.

### Any other MCP client

Use the same server entry in your client's config:

```json
{
  "mcpServers": {
    "dockhold": {
      "command": "npx",
      "args": ["-y", "dockhold", "mcp"]
    }
  }
}
```

If your client gives a server only a few seconds to start, the first `npx -y dockhold` download can be too slow for it. Install the CLI once with `npm i -g dockhold` and the same entry starts instantly.

## Sign in

The first time a tool needs your account it answers with a message that says to run `npx dockhold login` in a terminal. Run it, a browser tab opens, and you are done. The sign-in lasts 90 days and is shared by the CLI and every client above except Claude Code. Nothing else to configure.

In Claude Code, run `/mcp`, pick `dockhold`, and sign in in the browser tab that opens. You approve what Claude Code may do on your account.

## What it looks like

> **You:** put this online
>
> **AI:** Checked the project: it listens on `PORT` and has a Dockerfile. You are not signed in yet, so I am running `npx dockhold login`. A browser tab will open.
>
> *(you sign in, the tab says you are done)*
>
> **AI:** Signed in. Deploying with `npx dockhold deploy --name recipe-box`. Uploading, building...
>
> **AI:** Your app is live: https://recipe-box-a1b2c3.dockhold.app
>
> **You:** show me the logs
>
> **AI:** *(calls `get_app_logs`)* The last 100 lines: the server started on port 8080 and has served 3 requests. No errors.

Local folders deploy through the CLI, which needs no GitHub account. A GitHub repository deploys through the `deploy_app` tool. Deploys on every push need the repository connected to Dockhold (`list_github_repos` gives the `github_installation_id` to pass); a repository deployed by URL alone builds once.

## Tools

| Tool | Scope | What it does |
|---|---|---|
| `list_apps` | read | List your apps with id, status, and URL |
| `get_app_status` | read | Deploy status, URL, last commit, error message for one app |
| `get_app_logs` | read | Recent runtime logs for one app |
| `get_resource_usage` | read | Account pools (compute, database RAM, storage) and per-app sizes |
| `list_github_repos` | read | Your connected GitHub repos, with the id needed to deploy private ones |
| `deploy_app` | deploy | Deploy a GitHub repo as a live web app |
| `deploy_group` | deploy | Deploy several connected services in one go |
| `redeploy_app` | deploy | Zero-downtime restart of an app |
| `set_app_variable` | deploy | Set a non-secret environment variable and roll it out |
| `unset_app_variable` | deploy | Remove a plain environment variable and roll it out |
| `resize_app` | deploy | Change an app's memory |
| `resize_database` | deploy | Change a managed database's memory |
| `resize_database_storage` | deploy | Grow a managed database's disk |
| `set_app_storage` | deploy | Give an app storage that survives restarts and deploys, or grow it |
| `remove_app_storage` | deploy | Remove an app's storage and erase its files |

The CLI's browser sign-in (`npx dockhold login`) has the `read` and `deploy` scopes, which covers every tool above.

## Remote server (no CLI)

For a client that cannot run a local command, the same tools are served over Streamable HTTP at `https://api.dockhold.eu/mcp`.

**Sign in, no token.** Add `https://api.dockhold.eu/mcp` in ChatGPT (Plugins, then Add custom MCP server, with OAuth), claude.ai (a custom connector) or any MCP client with OAuth sign-in. The first time a tool needs your account, it sends you to sign in. A Dockhold screen lists what it may do: see your apps, deploy and manage them, and add secrets. Untick what you don't want. Disconnect it any time under API tokens in the dashboard sidebar, in "AI tools you connected". Claude Code: `claude mcp add --transport http dockhold https://api.dockhold.eu/mcp`, then sign in when asked (or run `/mcp` and choose Authenticate).

**API token, for CI and scripts.** Create a token under API tokens in the [Dockhold dashboard](https://app.dockhold.eu) sidebar (read-only, read+deploy, or with secrets), and pass it as a bearer:

```json
{
  "type": "streamable-http",
  "url": "https://api.dockhold.eu/mcp",
  "headers": { "Authorization": "Bearer dh_mcp_..." }
}
```

Claude Code: `claude mcp add --transport http dockhold https://api.dockhold.eu/mcp --header "Authorization: Bearer dh_mcp_..."`. This is the one setup that puts a token in a config file, so keep that file out of version control.

A dashboard token, or a sign-in connection where you leave the secrets box ticked, can carry the `secrets` scope, which unlocks five more tools over this connection: `set_app_secret`, `unset_app_secret`, `bind_app_secret`, `list_secrets`, `list_app_secrets`. The CLI's browser sign-in never has that scope. With the plugin, add secrets in the dashboard's Secrets section, so the value never passes through the conversation.

## Getting started with Dockhold

Dockhold is the easiest way to put your app online: push from GitHub or deploy from a folder, always on, secure by default. Sign in at [app.dockhold.eu](https://app.dockhold.eu). The free tier needs no card.
