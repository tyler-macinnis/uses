# CLAUDE.md

A public Markdown record of the owner's setup: what they use, what they're watching, and what they tried and dropped. One slash command keeps it current. No site, build, CI or code.

## Flow

- `/sync` compares what's installed with the list and asks about the differences.
- `/sync <change>` records one change in the owner's words, such as `watching owner/repo` or `dropped gstack: too heavy`.
- It commits and pushes straight to `main`.

Nothing here searches for or suggests new tools. The owner finds them; this repo only records them.

## Format

This is the only copy of the format: change it here, not in the command.

Everything lives in `README.md`, in three sections:

- **Using** has subsections in this order: Claude Code Plugins, Connectors (MCP), Claude Setup, Dev Tools, VS Code Extensions.
- **Watching** is one flat list.
- **Tried** is one flat list of things used and dropped, each with the owner's reason.

Lists are alphabetical by name, ignoring case.

```markdown
- [name](https://github.com/owner/repo) – One line on what it does.
- [name](https://github.com/owner/repo) – One line on what it does. **Enabled only when needed.**
- [name](https://github.com/owner/repo) – One line on what it does. **Dropped:** the owner's reason.
```

- En dash after the link. No versions, dates, stars or other tags.
- The second form is for plugins under Using that the owner keeps disabled and turns on when needed.
- The third form is for Tried only.
- VS Code extensions use their display name and link to `https://marketplace.visualstudio.com/items?itemName=<publisher.name>`. Their list sits inside a `<details>` block under the heading, with `<summary>Show the list</summary>` and a blank line before and after the list.
- Claude Setup entries have no link. The global `CLAUDE.md` is copied in full into a `<details>` block after the list, with `<summary>Show my global CLAUDE.md</summary>` and the file in a ` ```markdown ` fence.
- Write the one line from the tool's README or description, in plain words.

## Rules

- The repo is public: never add local paths, emails, tokens or anything else private. From local config, only a tool's name may appear, except the copy of the global `CLAUDE.md` under Claude Setup, once its text has been checked for anything private.
- No Claude attribution in commits or PRs.
