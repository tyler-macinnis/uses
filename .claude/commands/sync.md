---
description: Bring the list in line with what's installed, or record one change I describe
argument-hint: "[change, e.g. watching owner/repo, or dropped gstack: too heavy]"
---

Keep `README.md` matching my setup, in the format from CLAUDE.md, then commit, and push once I say yes. Change no other wording. Never search for or suggest tools I didn't name.

Change: "$ARGUMENTS". Empty means the full comparison.

## With a change

Make that one change: add something to Using, Watching or Tried, move it between them, or remove it. Find an existing entry by name or `owner/repo`, ignoring case. For something new, read its README or description to write the line. Ask only if I didn't say where it goes, or it's going to Tried and I gave no reason. Then skip to Write.

## Without one

Compare what's installed with Using:

- **Claude Code Plugins & Skills:** the plugins in `~/.claude/plugins/installed_plugins.json`, matched to a repo through their marketplace in `~/.claude/plugins/known_marketplaces.json`. A plugin set to `false` under `enabledPlugins` in `~/.claude/settings.json` is disabled but still counts as installed: it belongs under Situational Plugins. If it's listed anywhere else, ask Move or Skip. One already under Situational Plugins that's enabled right now is fine: leave it. Personal skills go under Claude Code Plugins & Skills: each folder in `~/.claude/skills/` with a `SKILL.md`, matched by name. They don't record their repo, so for a new one, ask me for the link.
- **Connectors (MCP):** the server names in `~/.claude.json` (top-level and per-project `mcpServers`). Read the names only. A listed connector with no local server is fine: account connectors such as Notion aren't in the local config.
- **VS Code Extensions:** `code --list-extensions`. Each extension's display name and description are in its `package.json` under `~/.vscode/extensions/`.

Claude Setup and Dev Tools are kept by hand: leave them alone unless I ask. The one exception is the copy of my global `CLAUDE.md` under Claude Setup: if it differs from `~/.claude/CLAUDE.md`, ask Update or Skip, and before updating check the new text for anything private.

Ask me about every difference with AskUserQuestion before writing anything: one question per tool, up to 4 per call, each saying what the tool does.

**Installed, not listed:** options Add, Skip. Add puts it under Using, moving it there if it's under Watching or Tried.

**Listed, not installed:** options Tried, Watching, Remove, Keep. For each Tried, ask why: offer two short reasons you drafted, and I can type my own.

## Write

Edit `README.md`. If anything changed, commit only that file (`git add -- README.md`) with a message naming the changes, such as `Sync: add Error Lens; drop gstack`. Report one line per change (`gstack: Using → Tried`). If nothing changed, say `Nothing to change.` and stop.

Then ask whether to push, with AskUserQuestion: options Push, Not now. On Push, `git push`. If the push is rejected, `git pull --rebase` and push again; on a conflict, stop and tell me.
