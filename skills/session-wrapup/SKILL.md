---
name: session-wrapup
description: >
  Check whether the current session has run long enough that results may be
  degrading, and if so prepare to close it: list anything not yet captured
  (code, configuration, documentation, GitHub issues, memories), and recommend
  next steps. Invoke when the user says "wrap up the session", "session
  wrap-up", "is this session degrading", "prepare to close this session", or
  "anything to capture before I delete this session".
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
3. **GitHub issues**
   - Problems found but not fixed, follow-ups deferred ("out of scope",
     "separate issue"), flaky or environment-specific failures, and TODOs the
     session added.
   - Check for existing issues before proposing new ones (`gh issue list
     --search "<keywords>" --state all`), so you don't propose duplicates. For
     each issue to create, draft a title, a short body with the evidence, and
     labels chosen from the repository's existing labels.
4. **Memories**
   - Durable, non-obvious conventions or pitfalls learned in this session that
     future sessions need. If the agent has a memory tool (in Copilot CLI,
     `store_memory`), store each qualifying one following its rules, or
     upvote the existing equivalent; otherwise propose where to record it.
5. **Session artifacts**
   - The session's plan, scratch files, and pending or in-progress todos (in
     Copilot CLI, `plan.md`, `files/`, and the session's SQL `todos` table).
     Anything still needed must move somewhere durable before the session is
     deleted.

## Phase 3: Report and recommend

Keep the report short and scannable:

1. **Verdict**: degrading, at risk, or healthy, with the signals.
2. **To capture before deleting**: a checklist grouped by Code and
   configuration, Documentation, GitHub issues, and Memories. Each item says
   where it lives now and where it should go. If nothing is left, say so.
3. **Next steps**: ordered actions, saying which ones the user must do (commit,
   push, submit a PR, delete the session) and which ones you can do now if
   they confirm (draft issues, write docs, store memories, clean up
   temporaries).
4. **Handoff prompt**: if work continues in a new session, write a short
   self-contained prompt with the branch, the state of the work, the open
   items, and links, so the next session can start cleanly. If a handoff
   board is configured (see below), present it as the card you will post,
   and list posting it among the items you can do; otherwise print the
   prompt for the user to copy.

Then offer to do the items you can do, and wait for the user's confirmation
before doing any of them.

## Handoff board

The user can keep a GitHub Project as an at-a-glance list of the next session
to start for each app. It is configured with the environment variable
`AGENTKIT_HANDOFF_PROJECT`, set to `<owner>/<project-number>` (for example
`octocat/1`). If it is unset, or `gh` can't read the project (it needs the
`project` token scope: `gh auth refresh -s project`), skip the board, print
the handoff prompt, and say why.

The board holds one open card per app. The app is the current repository's
name in lowercase.

1. **Draft the card.**
   - Title: `<app>: <next task in a few words>`.
   - Body: one or two sentences on what the next session should do and why,
     a line with the repository, branch, and any open PR, then the handoff
     prompt in a fenced `text` block so it can be copied as is.
2. **Find the card it replaces.** List the board's items and pick the
   app's existing cards: those whose `App` field is the app, or, when the
   board has no `App` option for it, whose title starts with `<app>:`.
   Ignore cards with status `Done`. Show the user the new card and the cards
   it would archive, then wait for confirmation.
3. **Post it**, after confirmation:

   ```bash
   OWNER=${AGENTKIT_HANDOFF_PROJECT%/*}; NUM=${AGENTKIT_HANDOFF_PROJECT#*/}
   PID=$(gh project view "$NUM" --owner "$OWNER" --format json --jq .id)
   gh project field-list "$NUM" --owner "$OWNER" --format json  # field and option IDs
   gh project item-list "$NUM" --owner "$OWNER" --format json --limit 200
   ID=$(gh project item-create "$NUM" --owner "$OWNER" --title "$TITLE" \
     --body "$BODY" --format json --jq .id)
   gh project item-edit --id "$ID" --project-id "$PID" \
     --field-id "$FIELD_ID" --single-select-option-id "$OPTION_ID"
   gh project item-archive "$NUM" --owner "$OWNER" --id "$OLD_ID"
   ```

   Set `Status` to `Todo` and `App` to the app when those fields and options
   exist. If the `App` field lacks an option for this app, don't edit the
   field's options (that rewrites every card's value); leave it unset and
   tell the user to add the option. Archive the replaced cards only after the
   new card is created, then give the user the new card's board URL.
