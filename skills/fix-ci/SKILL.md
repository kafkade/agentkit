---
name: fix-ci
description: >
  Diagnose and fix failing GitHub pull request checks: CI workflow jobs, required
  status checks, and merge gates. Finds the failing jobs, reads their logs, finds
  the root cause, reproduces it locally under the runner's conditions, fixes the
  cause (not the symptom), and verifies the fix. Invoke when the user says a PR
  "has failures", "CI is red", "checks failed", "fix the PR", "fix CI", or
  "the gate is failing".
---

# Fix CI — diagnose and fix failing pull request checks

Turn a red pull request green by fixing the cause of each failure. A passing
re-run is not a fix, and neither is loosening a test until it stops failing.

## Ground rules

- Follow the repository's agent instructions (`AGENTS.md`,
  `.github/copilot-instructions.md`, `CLAUDE.md`, `CONTRIBUTING.md`). They take
  precedence over this skill. In particular, if they say not to commit, push, or
  rerun workflows, leave those steps to the user.
- Diagnose from evidence, the job log and the runner's state, before changing
  anything. State the root cause in one sentence before writing the fix.
- Fix product bugs in the product. If a test exposes a real bug, the test was
  right.
- Change a test only when the test itself is wrong, for example a wrong
  assumption about the environment or an unspecified timing. Say why. Never
  delete a test, skip it, or widen a timeout just to get past the failure.
- Never call a failure flaky without evidence: the same commit passing and
  failing with no code change, or a known external outage. Name the
  nondeterminism you found, then remove it.
- Don't touch unrelated jobs, and don't disable or remove checks.

## Phase 1: Find what failed

1. **Find the PR and its checks.**
   - `gh pr view --json number,url,headRefName,headRefOid,statusCheckRollup`
     for the current branch, or the PR number or URL the user gave.
   - `gh pr checks <number>` to list every check with its state and link.
2. **Separate root failures from aggregates.** A summary gate (often named
   `Validate`, `CI`, or `required`) fails because a job it depends on failed.
   Look at the jobs it `needs:`.
   - If only the gate failed, read its own log: it may have failed on a
     *cancelled* or *skipped* job, a misconfigured `if:`, or a missing job name.
3. **Check the commit.** Confirm the failing run is for the PR's current head
   (`headRefOid`). If it ran on an older commit, it may already be fixed: report
   that, and don't fix it twice.
4. **Note non-gating jobs.** A failing job outside the required set doesn't
   block merging, but it's still worth fixing if it's in scope. Say which kind
   each failure is.

## Phase 2: Read the logs

1. **Get the failed job's log.**
   - `gh run view <run-id> --job <job-id> --log > /tmp/ci-<job-id>.log` saves
     it, so you search it instead of scrolling.
   - Use `--log-failed` for a shorter view when the failing step is obvious.
2. **Find the first real error, not the last line.** Search for:
   - `error:`, `##[error]`, `FAILED`, `panicked`, `Test Case .* failed`,
     `** TEST FAILED **`, `** BUILD FAILED **`, `Executed .* with [1-9]`,
     `exit code`, `Process completed with exit code`.
   - Skip known noise: deprecation warnings, simulator and XPC chatter,
     telemetry, cache misses.
3. **Read the context around it.** Look at the step name, the command, and the
   20–50 lines before it. For UI or integration tests, find the dumped state at
   the failure, such as the accessibility tree, screenshots, artifacts
   (`gh run download <run-id>`), or the server log.
4. **Classify the failure.** The class decides the fix.

   - **Compile / lint / format**: a compiler or linter error with `file:line`.
     Fix the code and run the same linter locally.
   - **Test assertion**: expected vs actual mismatch. Decide which side is
     wrong; fix the product or the expectation.
   - **Environment difference**: passes locally, fails on CI. It depends on OS,
     toolchain, locale, timezone, screen size, fresh state, permissions, or
     filesystem case. Reproduce the runner's condition locally, then make the
     code or test independent of it.
   - **Timing / ordering**: timeouts, races, "element not found", tests that
     depend on order. Find the missing wait or sync point; don't just raise
     the timeout.
   - **Dependency / supply chain**: an advisory, a yanked crate, a resolution
     or lockfile error, a registry outage. Update, pin, or document an ignore
     with a reason and a tracking issue.
   - **Workflow config**: a YAML error, a wrong `if:`, a bad path filter, a
     missing secret, or a renamed job that a required status check still
     expects. Fix the workflow, and flag any required-check or infrastructure
     change.
   - **Infrastructure**: a lost runner, network 5xx errors, the cache service
     down. Confirm with the error and the provider's status; only then rerun
     (or ask the user to).

## Phase 3: Reproduce locally

1. **Run the exact failing command** from the workflow, with the same flags,
   package set, features, configuration, and destination. Copy it from the
   workflow file, not from memory.
2. **If it passes locally, find what differs from the runner before changing
   code.** Compare:
   - toolchain and OS versions (from the log header);
   - environment variables, locale, and timezone;
   - fresh state vs your machine's state: caches, saved preferences, window or
     split-view positions, keychains, existing databases, generated files;
   - screen size and display (UI tests on hosted runners often run at
     1024×768);
   - parallelism and CPU speed, and how the window was activated.

   Reproduce the difference on purpose: delete the saved state, set the
   variable, or temporarily change a default. Then confirm the failure appears
   locally. Back up anything you delete, and restore it afterwards.
3. **Use the runner's evidence when you can't reproduce.** Make the smallest
   change that removes the dependency on the condition you identified. Record
   the reasoning, because CI will be the verification.
4. **Remove temporary diagnostics** (debug prints, changed defaults,
   test-only edits) before finishing. Check with `git diff`.

## Phase 4: Fix and verify

1. **Fix the root cause.** If it's a product bug that only CI exposed (for
   example a layout that breaks on a small screen or a fresh install), fix the
   product and say so: users would have hit it too.
2. **Make the test catch the issue again** if it didn't clearly do so. For
   example, assert the condition that failed (that an element can be hit, not
   just that it exists), or cover the runner's condition.
3. **Run the failing check locally, then the broader suite for that job**, to
   catch regressions in the same area. Also run the repo's format and lint
   checks for the files you touched.
4. **If the repository's rules allow it,** commit with a message describing the
   cause and push. Then watch the run with `gh pr checks <number> --watch`, or
   with `gh run watch`. Otherwise, tell the user the change is ready to commit.

## Phase 5: Report

Tell the user, briefly:

- which checks failed, which were the root failures, and which were gates or
  aggregates;
- the root cause of each, in plain language, with the evidence (log line,
  runner condition);
- the fix, and whether it fixed a real product bug, a test assumption, or the
  workflow;
- what you verified locally (commands and results), and what only CI can
  verify;
- anything left that needs the user: commit and push, a secret, a branch
  protection or infrastructure change, a rerun.
