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
| [session-wrapup](skills/session-wrapup/) | Check whether a long session's results may be degrading, list what still needs capturing (code, configuration, documentation, GitHub issues, memories), and recommend next steps before the session is deleted, with the remaining work as a handoff issue placed first in the repository's roadmap and anything private in a git-ignored `.local/HANDOFF.md` |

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
| [kafkade](presets/kafkade/) | Kafkade conventions for [Spec Kit](https://github.com/github/spec-kit): the constitution adopts `AGENTS.md`, specs trace to release requirement IDs and cover data, security, and recovery, plans carry a verification matrix, the maintainer approves each phase, and each feature gets its own branch (`/speckit-kafkade-switch` moves between them); agents stage, stash, pull, and push but only propose commits for the maintainer to run |

Presets are installed per repository with the Specify CLI, not by
`install.sh`; see the [preset README](presets/kafkade/README.md).

## Installation

Clone this repo and run the install script. Skills can be installed to any of
these user-level directories:

| Target | Directory | Agent |
|--------|-----------|-------|
| `copilot` | `~/.copilot/skills/` | GitHub Copilot CLI |
| `claude` | `~/.claude/skills/` | Claude Code |
| `agents` | `~/.agents/skills/` | Vendor-neutral (any compatible agent) |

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

The installer walks you through three steps:

1. **Select skills.** A checkbox list shows each skill with its version and
   status. New and outdated skills are preselected.
2. **Select targets.** A checkbox list shows each target directory and what
   would change there, for example `(1 new, 1 update)`. All targets are
   preselected.
3. **Confirm.** A summary shows the selected skills and targets. Press
   `Enter` or `y` to proceed.

In each list, use `↑`/`↓` (or `j`/`k`) to move, `space` to toggle, `a` to
toggle all, `Enter` to confirm, and `q` or `Esc` to cancel.

| Status | Meaning | Preselected |
|--------|---------|-------------|
| `not installed` | Not in any target directory | Yes |
| `up to date` | Identical in all targets | No |
| `update available (a -> b)` | The repo has a higher version | Yes |
| `modified (version not bumped)` | Content differs but versions match. Either the repo changed without a version bump, or an installed copy was edited | Yes |
| `installed is newer (a > b)` | The installed version is higher than the repo's. Run `git pull` first | No (never downgrades) |
| `partially installed (n/3 targets)` | Missing from some targets | Yes |

Skip the menus with these options:

| Action | macOS / Linux | Windows |
|--------|---------------|---------|
| Install or update all skills | `./install.sh --all` | `.\install.ps1 -All` |
| Install or update specific skills | `./install.sh pr-ready staff-explain` | `.\install.ps1 -Skill pr-ready,staff-explain` |
| Limit to specific targets | `./install.sh --all --target copilot,claude` | `.\install.ps1 -All -Target copilot,claude` |
| Show status only | `./install.sh --list` | `.\install.ps1 -List` |

Without a target option, these commands use all targets. When input isn't
interactive (for example, in CI), all skills are installed to all targets.

### Updating

Pull the latest changes and re-run the script. New and outdated skills are
preselected, so you can press `Enter` through each step:

```bash
git pull
./install.sh        # macOS/Linux
.\install.ps1       # Windows
```

### Uninstalling

The uninstall option uses the same steps, listing only installed skills and
preselecting the targets where they're installed. Combine it with
`--all` / `-All`, skill names, or a target option to skip the menus.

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
2. Add a `SKILL.md` with YAML frontmatter (`name`, `description`, and
   `metadata.version`, starting at `"1.0.0"`) and instructions. Bump the
   version with every change: patch for wording, minor for new sections or
   modes, major for changed invocation or output format.
3. Optionally add scripts or supplementary files in `scripts/`, `references/`, or `assets/`
4. Add the skill to the Available Skills table in this README
5. Run `./install.sh` to install locally (both installers discover skills automatically)
6. Validate with `gh skill publish --dry-run` (if using gh CLI ≥ 2.90.0)

## License

MIT
