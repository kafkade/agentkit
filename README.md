# Kafkade Agentkit

Reusable [agent skills](https://agentskills.io/specification) shared across all
Kafkade projects. Compatible with **GitHub Copilot CLI**, **Claude Code**, and
any agent supporting the [Agent Skills open standard](https://github.com/agentskills/agentskills).

## Available Skills

| Skill | Description |
|-------|-------------|
| [pr-ready](skills/pr-ready/) | Generate PR descriptions, update changelogs, and run quality checks — auto-detects project type (Rust, Node.js, Go, Python, .NET, Java) |
| [second-brain](skills/second-brain/) | Distill conversations into Obsidian inbox notes with verified connections, then explicitly promote reviewed ideas into atomic Zettelkasten drafts |
| [rubberduck](skills/rubberduck/) | Have a separate AI model critique a plan or implementation, fix what it finds, and iterate until no blocking issues remain — only when a prompt asks to rubberduck or review with another model |
| [fix-ci](skills/fix-ci/) | Diagnose and fix failing pull request checks and merge gates: read the failed job logs, find the root cause, reproduce the runner's conditions locally, fix the cause (not the symptom), and verify |
| [session-wrapup](skills/session-wrapup/) | Check whether a long session's results may be degrading, list what still needs capturing (code, configuration, documentation, GitHub issues, memories), and recommend next steps and a handoff prompt before the session is deleted |

### Second Brain

Manually invoke `/second-brain` to capture worthwhile thoughts for review,
`/second-brain preview` to inspect without saving, or
`/second-brain promote <inbox note>` to develop reviewed ideas into atomic drafts.
Use `/second-brain transcript` only when you want the available dialogue saved
as source material rather than distilled knowledge.

The default vault is `obsidian/main` under your home directory. To use another
location, explicitly include its path in the invocation. The skill expects the
existing PARA + Zettelkasten layout documented in
[its vault contract](skills/second-brain/SKILL.md#vault-contract), including
`_inbox/`, flat `notes/`, and `_meta/templates/tpl-note.md`; it does not create
or reorganize a vault. Captures use `needs-review`, preserve attribution, and
link only to verified notes. Existing notes are not edited without permission.

## Spec Kit Presets

| Preset | Description |
|--------|-------------|
| [kafkade](presets/kafkade/) | Kafkade conventions for [Spec Kit](https://github.com/github/spec-kit): the constitution adopts `AGENTS.md`, specs trace to release requirement IDs and cover data, security, and recovery, plans carry a verification matrix, and the maintainer approves each phase |

Presets are installed per repository with the Specify CLI, not by
`install.sh`; see the [preset README](presets/kafkade/README.md).

## Installation

Clone this repo and run the install script. Skills are copied to all three
user-level directories so they work everywhere:

- `~/.copilot/skills/` — GitHub Copilot CLI
- `~/.claude/skills/` — Claude Code
- `~/.agents/skills/` — Vendor-neutral (any compatible agent)

**macOS / Linux:**

```bash
git clone https://github.com/kafkade/agentkit.git
cd agentkit
./install.sh
```

**Windows (PowerShell):**

```powershell
git clone https://github.com/kafkade/agentkit.git
cd agentkit
.\install.ps1
```

### Updating

Pull the latest changes and re-run the script:

```bash
git pull
./install.sh        # macOS/Linux
.\install.ps1       # Windows
```

### Uninstalling

```bash
./install.sh --uninstall        # macOS/Linux
.\install.ps1 -Uninstall        # Windows
```

### Using `gh skill` (gh CLI ≥ 2.90.0)

If you have a recent version of the GitHub CLI, you can also install
individual skills directly:

```bash
gh skill install kafkade/agentkit pr-ready --scope user
gh skill update pr-ready
```

### Custom install location

Set `COPILOT_HOME` or `CLAUDE_HOME` environment variables to override the
default install paths for Copilot or Claude respectively.

## Adding New Skills

1. Create a new directory under `skills/` (lowercase, hyphenated)
2. Add a `SKILL.md` with YAML frontmatter (`name`, `description`) and instructions
3. Optionally add scripts or supplementary files in `scripts/`, `references/`, or `assets/`
4. Add the skill to the Available Skills table in this README
5. Run `./install.sh` to install locally (both installers discover skills automatically)
6. Validate with `gh skill publish --dry-run` (if using gh CLI ≥ 2.90.0)

## License

MIT
