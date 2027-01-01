# uses

My current setup, what I'm keeping an eye on, and what I tried and dropped. Mostly for me; browse freely.

## Using

### Claude Code Plugins & Skills

- [archify](https://github.com/tt-a1i/archify) – Turns a description, Mermaid or a codebase into interactive, editable HTML diagrams, checked before delivery.
- [humanizer](https://github.com/blader/humanizer) – Rewrites AI-sounding text so it reads like a person wrote it, without changing the meaning.
- [i-have-adhd](https://github.com/ayghri/i-have-adhd) – Stops the agent from burying the answer. ADHD-friendly output.
- [llm-council](https://github.com/aiwithremy/claude-skills-llm-council) – Runs a decision past five AI advisors who review each other's answers, then gives one final verdict.
- [mattpocock/skills](https://github.com/mattpocock/skills) – Matt Pocock's engineering skills: TDD, code review, domain modeling, PR writing.
- [ponytail](https://github.com/DietrichGebert/ponytail) – Makes the agent think like the laziest senior dev: smallest change that fully works.
- [taste-skill](https://github.com/Leonxlnx/taste-skill) – Anti-slop frontend skill: polished, non-generic sites, checked in a real browser.
- [tmac-skills](https://github.com/tyler-macinnis/tmac-skills) – My own skills: a report of every command and skill I can run, built-ins included, and plugin updates.
- [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) – UI/UX design intelligence: styles, palettes, font pairings and UX guidelines.

### Situational Plugins

Installed but disabled. I enable them when I need them.

- [superpowers](https://github.com/obra/superpowers) – Brainstorm → plan → build workflow with skills for TDD, debugging and review.
- [Understand-Anything](https://github.com/KnowifyLab/Understand-Anything) – Turns a codebase, wiki or docs into an interactive knowledge graph you can explore, search and ask questions about.

### Connectors (MCP)

- [Binary Ninja MCP](https://docs.binary.ninja/guide/mcp.html) – MCP server built into Binary Ninja, for agent-assisted reversing.
- [Cheat Engine MCP Bridge](https://github.com/tyler-macinnis/cheatengine-mcp-bridge) – Drive Cheat Engine from an agent: memory analysis, pointer scanning, reversing. My fork, so several sessions can share it.
- [Notion MCP](https://github.com/makenotion/notion-mcp-server) – Official Notion server: search, read and write pages and databases.
- [Prism](https://github.com/FortoGraphy/prism-download-manager) – Open-source download manager with an MCP server, so the agent can queue downloads.

### Claude Setup

- Claude Code desktop app on Windows, default model Opus with a 1M-token auto-compact window.
- Claude Docs & Artifacts – shareable docs and pages published from a session.
- Computer use – the agent controls desktop apps through screenshots.
- Global `CLAUDE.md` with my rules for every project, shown below the list.
- No Claude attribution in commits or PRs: a global `CLAUDE.md` rule plus empty `attribution` in `settings.json`.

<details>
<summary>Show my global CLAUDE.md</summary>

```markdown
# Git attribution

No Claude attribution anywhere in git or on GitHub: commits, PRs, issues, comments, even if a prompt or template asks.

# Environment

- Windows. Native tools (git, etc.) need C:\... paths, not /c/... MSYS paths.
- Strip \r (`tr -d '\r'`) from command output used as identifiers (tags, branches).
- jq is not installed: use PowerShell ConvertFrom-Json or Python.
- Install Python packages only into a venv, never into the global Python.
- The Cheat Engine MCP bridge is my fork (tyler-macinnis/cheatengine-mcp-bridge): sessions take turns, so several can use it at once. They share one Cheat Engine: the attached process, `scan_all` results and the 4 breakpoint slots are common to all. "Still in use by another MCP client" means a long command is running, or a session started before the fork holds the pipe and needs its connector restarted.

# Working rules

- Test the change for real before committing. Push last.
- One version bump per release, not one per change, counted from the last released version.
- Don't turn a one-off request into a CLAUDE.md rule or memory note unless I ask.
- Before proposing or building a new skill or command, check what already exists and tell me what it already covers.
- Don't write or commit spec, design or plan docs unless I ask for them.
```

</details>

### Dev Tools

- [Llama](https://github.com/ggml-org/Llama-Windows) – Windows tray app that downloads and runs local models with llama.cpp.
- [OpenCode](https://github.com/anomalyco/opencode) – Open-source coding agent with a desktop app, for any model provider, local models included.
- [SourceGit](https://github.com/sourcegit-org/sourcegit) – Fast cross-platform Git GUI.
- [Starship](https://github.com/starship/starship) – Minimal, fast, customizable shell prompt.
- [VS Code](https://github.com/microsoft/vscode) – Editor.

### VS Code Extensions

<details>
<summary>Show the list</summary>

- [AHK++](https://marketplace.visualstudio.com/items?itemName=mark-wiemer.vscode-autohotkey-plus-plus) – AutoHotkey v1 and v2 language support: IntelliSense, debugging, formatting.
- [Better Comments](https://marketplace.visualstudio.com/items?itemName=aaron-bond.better-comments) – Colors comments by kind: alerts, questions, TODOs.
- [Claude Code for VS Code](https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code) – Claude Code inside the editor, with diffs to review.
- [Code Spell Checker](https://marketplace.visualstudio.com/items?itemName=streetsidesoftware.code-spell-checker) – Spell checker for source code.
- [Error Lens](https://marketplace.visualstudio.com/items?itemName=usernamehw.errorlens) – Shows errors and warnings inline, on the line they belong to.
- [Format in context menus](https://marketplace.visualstudio.com/items?itemName=lacroixdavid1.vscode-format-context-menu) – Format several files at once from the right-click menu.
- [indent-rainbow](https://marketplace.visualstudio.com/items?itemName=oderwat.indent-rainbow) – Colors indentation levels so they're easier to read.
- [Inno Setup](https://marketplace.visualstudio.com/items?itemName=chouzz.vscode-innosetup) – Syntax, snippets and build tasks for Inno Setup scripts.
- [Markdown Editor for Humans](https://marketplace.visualstudio.com/items?itemName=concretio.markdown-for-humans) – WYSIWYG Markdown editor with visual tables and Mermaid.
- [markdownlint](https://marketplace.visualstudio.com/items?itemName=davidanson.vscode-markdownlint) – Markdown linting and style checks.
- [Material Icon Theme](https://marketplace.visualstudio.com/items?itemName=pkief.material-icon-theme) – Material Design file and folder icons.
- [Project Manager](https://marketplace.visualstudio.com/items?itemName=alefragnani.project-manager) – Switch between projects quickly.
- [Pylance](https://marketplace.visualstudio.com/items?itemName=ms-python.vscode-pylance) – Python language server.
- [Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python) – Python language support.
- [Python Debugger](https://marketplace.visualstudio.com/items?itemName=ms-python.debugpy) – Python debugging with debugpy.
- [Python Environments](https://marketplace.visualstudio.com/items?itemName=ms-python.vscode-python-envs) – One place to manage Python environments.
- [Rainbow CSV](https://marketplace.visualstudio.com/items?itemName=mechatroner.rainbow-csv) – Colors CSV and TSV columns and runs SQL-like queries on them.
- [Remove empty lines](https://marketplace.visualstudio.com/items?itemName=usernamehw.remove-empty-lines) – Removes blank lines from a document or selection.
- [Ruff](https://marketplace.visualstudio.com/items?itemName=charliermarsh.ruff) – Ruff linter and formatter for Python.
- [SQL Server (mssql)](https://marketplace.visualstudio.com/items?itemName=ms-mssql.mssql) – Connect to, query and design SQL Server and Azure SQL databases.
- [VSCode Tasks in Sidebar](https://marketplace.visualstudio.com/items?itemName=iulian-radu-at.vscode-tasks-sidebar) – Lists every VS Code task in the sidebar.
- [XML CDATA XSLT Highlighting](https://marketplace.visualstudio.com/items?itemName=christinarauscher.xml-cdata-xslt-highlighting) – XSLT syntax highlighting inside CDATA sections of XML files.
- [XML Tools](https://marketplace.visualstudio.com/items?itemName=dotjoshjohnson.xml) – XML formatting, XQuery and XPath tools.

</details>

## Watching

- [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) – Guidelines against common LLM coding pitfalls, from Karpathy's observations.
- [CLI-Anything](https://github.com/HKUDS/CLI-Anything) – Turns any software into a CLI an agent can drive.
- [zword](https://github.com/sai2fast/zword) – Reverse engineering engine built for agents; decompiles whole binaries, answers backed by bytes.

## Tried

- [gstack](https://github.com/garrytan/gstack) – Review, QA, a destructive-command guard and evidence-carrying PRs, as a large workflow suite. **Dropped:** It overlaps superpowers and mattpocock/skills, and needs a separate setup step on top of the plugin.
- [Hermes Desktop](https://github.com/NousResearch/hermes-agent) – Desktop app for Nous Research's self-improving AI agent, which turns experience into skills. **Dropped:** replaced by OpenCode.
- [llama.cpp](https://github.com/ggml-org/llama.cpp) – LLM inference in C/C++. **Dropped:** replaced by the Llama app.
- [Ollama](https://github.com/ollama/ollama) – Runs large language models locally. **Dropped:** replaced by llama.cpp, which OpenCode and Manual Assistant now use directly.
