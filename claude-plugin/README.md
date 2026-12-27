# Dockhold for Claude Code

Put the project you are working on online. Say "put this online" and Claude uploads the current folder to [Dockhold](https://dockhold.eu), builds it there, and gives you a live HTTPS URL. After that, Claude can look after the app through Dockhold's tools.

You need a Dockhold account. The free tier needs no card. Uploading a folder also needs Node.js 22 or newer on your computer.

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
- **A connection to Dockhold's MCP server** at `https://api.dockhold.eu/mcp`, run by Dockhold. Its tools can:
  - list your apps and read their status, logs and resource use
  - list the GitHub repositories you connected to Dockhold, and deploy from a repository or from files Claude sends
  - restart and rebuild apps, set and remove variables, and resize apps and databases
  - add storage to an app, or remove it, which erases the files in it
  - store secrets and attach them to apps, if you allow that when you sign in. No tool returns a stored secret's value.

The plugin has no hooks, no scripts and no program of its own.

## What it runs

To upload a folder, the skill has Claude run Dockhold's own command-line tool, downloaded from npm, at one fixed version: `npx dockhold@0.3.1`. Its source is at [github.com/dockhold/cli](https://github.com/dockhold/cli). The skill uses its `login`, `list`, `deploy` and `logs` commands. A newer version is used only when a new version of this plugin names it.

The first deploy writes `.dockhold/app.json` in your project, which records which app the folder belongs to (for a build output folder such as `dist`, a file under `.dockhold/folders/` in the project), and adds `.dockhold/` to your `.gitignore` if there is one. While it uploads, the tool keeps a packed copy of the folder in your system's temporary folder, then deletes it.

If the project needs a `Dockerfile` or a small fix to start on Dockhold, Claude makes that change in your project.

## What it sends, and where

Everything goes to Dockhold, the service you are deploying to. Project uploads go straight to the file storage Dockhold uses, through a link made for that upload. The [privacy policy](https://app.dockhold.eu/legal?tab=privacy) names the companies Dockhold works with.

- **Your project folder, when you deploy.** Dockhold needs the files to build and run the app. It always leaves out `.git`, `node_modules`, any file or folder whose name starts with `.env`, and value files such as `prod.env` unless your `.dockholdignore` names them. It also leaves out what your `.gitignore` files exclude: those in that folder, below it, and above it up to the top of the git repository, and the repository's own `.git/info/exclude`. The ignore file from your personal git settings is not read. Everything else is uploaded, so if a key or password sits in a file with another name, list that file in a `.dockholdignore` in the folder you deploy. A line that starts with `!` in `.dockholdignore` brings a file back. A value file needs a line with its exact name, and a name that starts with `.env` never comes back.
- **The app's name and settings**, such as the variables you ask Claude to set.
- **The details of each tool call**, such as which app's logs to read, or the files Claude deploys through a tool.
- **A short label when you sign in**, such as `claude-plugin`, so Dockhold can count where sign-ups come from.

## Signing in

There are two sign-ins, both in your browser on Dockhold's site. You never paste a password or a token into the chat.

- **The command-line tool** signs in the first time you deploy a folder. It saves an access token on your computer in `~/.config/dockhold/config.json`, which on macOS and Linux only your user can read. The token expires after 90 days. If `DOCKHOLD_TOKEN` is set in your environment, the tool uses that token instead.
- **The MCP server** uses OAuth. Run `/mcp`, pick `dockhold`, and approve what Claude may do on your account.

End either one at any time under API tokens in the [Dockhold dashboard](https://app.dockhold.eu). It stops working at once. The saved file stays on your computer until you delete it.

API keys and passwords your app needs are added in the dashboard, under Secrets. The skill tells Claude not to ask for them in the chat.

## If something goes wrong

- **The Dockhold tools are missing or ask you to sign in:** run `/mcp`, pick `dockhold`, and sign in.
- **The build fails:** ask Claude to read the build log.
- **The app is built but does not answer:** it has to listen on the port in the `PORT` variable, on `0.0.0.0`.

More help: [the docs](https://dockhold.eu/docs/recipes/deploy-from-your-ai-tool) or support@dockhold.eu.

[Privacy policy](https://app.dockhold.eu/legal?tab=privacy). License: MIT.
