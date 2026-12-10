# Dockhold for Claude Code

Put the project you are working on online. Say "put this online" and Claude uploads the current folder to [Dockhold](https://dockhold.eu), builds it there, and gives you a live HTTPS URL. After that, Claude can read the app's status and logs, set variables, and resize the app and its database.

You need a Dockhold account. The free tier needs no card. Uploading a folder also needs Node.js 18.19 or newer on your computer.

## Install

```
/plugin install dockhold --marketplace dockhold/mcp
```

## Try it

- "Put this project online."
- "The deploy failed. Read the build log and fix the app."
- "Show me the last logs of my recipe-box app."
- "Set LOG_LEVEL to debug on recipe-box."

## What is in the plugin

- **The `deploy` skill**, one text file with the steps Claude follows. It does not send Claude to any web page for instructions.
- **A connection to Dockhold's MCP server** at `https://api.dockhold.eu/mcp`, run by Dockhold.

The plugin has no hooks, no scripts and no program of its own.

## What it runs

To upload a folder, the skill has Claude run Dockhold's own command-line tool from npm, at one fixed version: `npx dockhold@0.2.6`. Its source is at [github.com/dockhold/cli](https://github.com/dockhold/cli). The skill uses its `login`, `list`, `deploy` and `logs` commands. A newer version is used only when a new version of this plugin names it.

The first deploy writes `.dockhold/app.json` in your project, which records which app the folder belongs to, and adds `.dockhold/` to your `.gitignore` if there is one.

If the project needs a `Dockerfile` or a small fix to start on Dockhold, Claude makes that change in your project.

## What it sends, and where

Everything goes to Dockhold, the service you are deploying to.

- **Your project folder, when you deploy.** Dockhold needs the files to build and run the app. Left out of every upload: `.git`, `node_modules`, and any file or folder whose name starts with `.env`. Files your `.gitignore` or `.dockholdignore` exclude are left out too.
- **The app's name and settings**, such as the variables you ask Claude to set.
- **The details of each tool call**, such as which app's logs to read.
- **A label, `claude-plugin`, when you sign in with the command-line tool**, so Dockhold can count sign-ups that came from this plugin.

## Signing in

There are two sign-ins, both in your browser on Dockhold's site. You never paste a password or a token into the chat.

- **The command-line tool** signs in the first time you deploy a folder. It saves an access token on your computer in `~/.config/dockhold/config.json`, which on macOS and Linux only your user can read. The token expires after 90 days.
- **The MCP server** uses OAuth. Run `/mcp`, pick `dockhold`, and approve what Claude may do on your account.

End either one at any time under API tokens in the [Dockhold dashboard](https://app.dockhold.eu).

API keys and passwords your app needs are added in the dashboard, under Secrets. The skill tells Claude not to ask for them in the chat.

## If something goes wrong

- **The Dockhold tools are missing or ask you to sign in:** run `/mcp`, pick `dockhold`, and sign in.
- **The build fails:** ask Claude to read the build log.
- **The app is built but does not answer:** it has to listen on the port in the `PORT` variable, on `0.0.0.0`.

More help: [the docs](https://dockhold.eu/docs/recipes/deploy-from-your-ai-tool) or support@dockhold.eu.

[Privacy policy](https://app.dockhold.eu/legal?tab=privacy). License: MIT.
