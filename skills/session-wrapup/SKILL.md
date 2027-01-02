---
name: session-wrapup
description: >
  Check whether the current session has run long enough that results may be
  degrading, and if so prepare to close it: list anything not yet captured
  (code, configuration, documentation, GitHub issues, memories), and recommend
  next steps. Invoke when the user says "wrap up the session", "session
  wrap-up", "is this session degrading", "prepare to close this session", or
  "anything to capture before I delete this session".
metadata:
  version: "2.1.0"
---

# Session wrap-up: check for degradation, capture loose ends, hand off

The user thinks this session has run long enough that results may be degrading.
Confirm or refute that with evidence, find everything from the session that
still needs capturing in code, configuration, documentation, or GitHub issues,
and recommend next steps so the session can be closed and deleted safely.

## Ground rules

- Follow the repository's agent instructions (`AGENTS.md`,
  `.github/copilot-instructions.md`, `CLAUDE.md`, `CONTRIBUTING.md`). They
  take precedence over this skill. In particular, never commit, push, or open
  pull requests if they forbid it; leave those steps to the user.
- This is an analysis. Don't create GitHub issues or project cards, change
  files, or delete anything without the user's confirmation. You can't close
  or delete the session yourself: tell the user when it's safe to.
- Base every claim on evidence: the session's checkpoints, `git` state, files,
  and the conversation. If you can't recall the details of earlier work, read
  the checkpoints rather than guessing.

## Phase 1: Is the session degrading?

1. **Gather signals.**
   - How many times the context has been compacted or summarized (in Copilot
     CLI, the session folder's `checkpoints/index.md`). Each compaction
     replaces detail with a summary.
   - How long the session has been running, and how many distinct tasks it
     has covered.
   - Signs in the conversation itself: details forgotten or asked for again,
     repeated mistakes, contradicting earlier decisions, redoing finished
     work, losing track of which branch or files are in play, or instructions
     the user had to repeat.
2. **Give a verdict**: *degrading*, *at risk*, or *healthy*. Back it with the
   specific signals you found. Agree with the user only if the evidence
   supports it; say so if it doesn't.

## Phase 2: Inventory what isn't captured

Check each area, and list only what needs action.

1. **Code and configuration**
   - `git status --short`, `git branch --show-current`, `git stash list`, and
     local branches not yet pushed (`git branch -vv`, looking for missing or
     "ahead" upstreams).
   - Uncommitted changes: what they are, and whether they're complete and
     verified or half-done.
   - Pull request drafts not yet submitted (for example `.pr-ready/*.json`).
   - Temporary files, debug prints, or diagnostic changes the session left
     behind (`git diff` and the scratch locations it used, such as `/tmp/ci-*`).
   - Running background shells, subagents, or servers that should be stopped
     (in Copilot CLI, `list_bash` and `list_agents`).
   - Machine-level configuration the session changed outside the repo (skills,
     settings, simulators, defaults), so the user knows it exists.
2. **Documentation**
   - Decisions, gotchas, or workarounds found during the session that exist
     only in the conversation. Each belongs somewhere durable: a README, an
     ADR, a validation doc, a code comment, or the CHANGELOG `[Unreleased]`
     section for user-facing changes.
   - Working rules and conventions learned in the session (how to run a tool,
     a pitfall, a rule for agents) go in the documentation they belong to, such
     as `AGENTS.md`, `CONTRIBUTING.md`, or a tool's README. The next session may
     run in another agent or harness that can't see this one's memories. Check
     first whether the rule is already documented.
3. **GitHub issues**
   - Problems found but not fixed, follow-ups deferred ("out of scope",
     "separate issue"), flaky or environment-specific failures, and TODOs the
     session added.
   - Check for existing issues before proposing new ones (`gh issue list
     --search "<keywords>" --state all`), so you don't propose duplicates. For
     each issue to create, draft a title, a short body with the evidence, and
     labels chosen from the repository's existing labels.
4. **Memories**
   - Only for what has no place in a document, such as a personal preference
     that spans repositories. If the agent has a memory tool (in Copilot CLI,
     `store_memory`), store each qualifying one following its rules, or upvote
     the existing equivalent. Prefer documentation (item 2) whenever it fits.
5. **Session artifacts**
   - The session's plan, scratch files, and pending or in-progress todos (in
     Copilot CLI, `plan.md`, `files/`, and the session's SQL `todos` table).
     Anything still needed must move somewhere durable before the session is
     deleted.
6. **Private details**
   - Anything the next session needs that mustn't be published: unfixed
     weaknesses, security findings, undecided security questions, private
     infrastructure, or details the repository's instructions keep out of
     public issues. These go in the private handoff note (see below), not in
     the handoff issue.

## Phase 3: Report and recommend

Keep the report short and scannable:

1. **Verdict**: degrading, at risk, or healthy, with the signals.
2. **To capture before deleting**: a checklist grouped by Code and
   configuration, Documentation, GitHub issues, Memories, and Private
   details. Each item says where it lives now and where it should go. If
   nothing is left, say so.
3. **Next steps**: ordered actions, saying which ones the user must do (commit,
   push, submit a PR, delete the session) and which ones you can do now if
   they confirm (draft issues, write docs, store memories, clean up
   temporaries).
4. **Handoff issue**: if work continues in a new session, write a short
   self-contained prompt with the branch, the state of the work, the open
   items, and links, so the next session can start cleanly. Present it as the
   handoff issue you will create (see below), and list creating it among the
   items you can do. If there are private details, list refreshing the private
   handoff note among them too.

Then offer to do the items you can do, and wait for the user's confirmation
before doing any of them.

## Handoff issue

The work a session leaves behind is the next thing to do in that repository,
before anything else in its queue. So it becomes an issue in the repository the
skill is invoked in, placed first in that repository's roadmap with the highest
priority. Keep at most one open handoff issue per repository.

1. **Draft the issue.**
   - Title: `Session handoff: <next task in a few words>`.
   - Body: one or two sentences on what the next session should do and why; a
     line with the repository, branch, and any open PR; a checklist of the
     items still to capture or do, each saying who does it (the user or an
     agent); then the handoff prompt in a fenced `text` block so it can be
     copied as is.
   - The issue is the checklist of remaining work and may be public. Never put
     private details in it. When a private handoff note exists, the prompt tells
     the next session to read `.local/HANDOFF.md`, without saying what's in it.
   - Labels: only labels the repository already has. If it has priority
     labels (for example `P0` or `priority:high`), use the highest. Otherwise
     start the body with "**Priority: highest.** Do this before any other work
     in this repository."
2. **Find the roadmap.** Look, in this order, and use the first that exists:
   - an open tracking issue that orders the work, usually titled `Roadmap…`
     and holding the queue as sub-issues and an ordered list in its body
     (`gh issue list --state open --search "Roadmap in:title"`);
   - otherwise, the repository's current open milestone: the one its roadmap
     or release-scope document names as current, or the earliest open one.

   If there is neither, say so; the issue is still created.
3. **Find the handoff issue it replaces**: open issues whose title starts with
   `Session handoff:`.
4. **Show the user** the draft issue, where it will go in the roadmap, and the
   handoff issue it would close, then wait for confirmation.
5. **Create and place it**, after confirmation:

   ```bash
   URL=$(gh issue create --title "$TITLE" --body-file handoff.md --label "$LABEL")
   NEW=${URL##*/}
   NEW_ID=$(gh api "repos/{owner}/{repo}/issues/$NEW" --jq .id)

   # A roadmap issue: make the handoff its first sub-issue ...
   gh api -X POST "repos/{owner}/{repo}/issues/$ROADMAP/sub_issues" -F sub_issue_id="$NEW_ID"
   FIRST_ID=$(gh api "repos/{owner}/{repo}/issues/$ROADMAP/sub_issues" --jq '.[0].id')
   gh api -X PATCH "repos/{owner}/{repo}/issues/$ROADMAP/sub_issues/priority" \
     -F sub_issue_id="$NEW_ID" -F before_id="$FIRST_ID"
   # ... and put it first in the roadmap's ordered list, with the highest
   # priority the list uses: edit the body with `gh issue edit --body-file`.

   # A milestone instead:
   gh issue edit "$NEW" --milestone "$MILESTONE"

   # Close the handoff issue it replaces:
   gh issue close "$OLD" --reason "not planned" --comment "Superseded by #$NEW."
   ```

   Close the replaced handoff issue only after the new one is placed, then
   give the user the new issue's URL and its place in the roadmap.

## Private handoff note

The handoff issue holds the work. The private note holds only what can't be
public. Together they replace a single handoff document.

- **Where:** `.local/HANDOFF.md` in the repository, which Git must ignore.
  Check with `git check-ignore -q .local/HANDOFF.md` before writing. If it
  isn't ignored, propose adding `/.local/` to `.gitignore` and wait for the
  user. Never write private details to a file Git could commit.
- **What:** only the private details from Phase 2, each with the date it was
  last checked and where it came from. Leave out the state of the work, the
  next steps, the handoff prompt, and working rules. Those live in the issue
  and in the documentation, so the note doesn't go stale with them.
- **When:** only if the session found private details, or the note already
  exists. Rewrite the note to the current state rather than adding to it. Drop
  items that were resolved or published, and say what you dropped. It is
  untracked, so show the user the draft and back up the old note (for example
  to the session folder) before replacing it.
- Never quote the note in an issue, pull request, commit, or other public place.
