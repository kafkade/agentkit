---
name: rubberduck
description: >
  Get an independent critique of a plan or an implementation from a different AI
  model before acting on it or submitting it, then fix what it finds and iterate
  until no blocking issues remain. Use ONLY when the user's prompt asks to
  "rubberduck" / "rubber-duck" a plan or implementation, or asks for a review
  "with a separate model" / "with a different model" / "second opinion from
  another model". Do not use it otherwise.
---

# Rubberduck — independent review by a separate model

Ask a different model to attack your plan or your implementation, act on what it
finds, and repeat until it reports no blocking issues. The point is a genuinely
independent second look: a model from another family catches mistakes the one
you're running on tends to repeat.

## When this applies

Only when the user explicitly asks to rubberduck, or to review with a separate or
different model. The request usually covers **both** the plan and the
implementation ("rubberduck your plan and implementation"); if it names only one,
do only that one.

## Choosing the reviewer

- Use your environment's review-agent mechanism (for example a `rubber-duck`
  agent type, or a general sub-agent) with an explicit **model override**.
- Pick a model from a **different vendor or family** than the one you are running
  on. Use the same reviewer model for every round of one review, so it can check
  its own findings were addressed.
- For a later "fresh eyes" pass, or when the user asks again after a converged
  review, use a model from yet another family rather than repeating the first.
- Tell the user which model reviewed.

## Reviewing a plan (before writing code)

1. **Investigate first.** Read the code, the issue, and the governing docs so the
   plan rests on facts. Don't send a speculative plan.
2. **Write the plan to a file** outside the repository (for example the session
   folder): what changes, where, why, how it will be verified. Record facts you
   relied on, with file paths.
3. **Brief the reviewer completely.** It has none of your context:
   - repository path and branch; the plan file path; the issue (`gh issue view N`)
   - governing documents (ADRs, scope/requirements docs, contributor guides)
   - **fixed decisions** the user made — the reviewer may flag inconsistencies but
     must not relitigate them
   - specific risks to evaluate, and the files to verify claims against
   - "Do NOT modify files"
   - requested output: **Blocking / Important / Nits**, each with `file:line`
     evidence and a concrete fix, concise
4. **Verify every finding against the code** before acting. Reviewers are wrong
   sometimes; a finding that doesn't hold up is noted and dropped.
5. **Revise the plan**: append a "Revisions after review" section rather than
   silently rewriting it, so the reasoning stays visible.

## Reviewing an implementation (before submitting)

1. **Verify first, review second.** Run the repository's real checks (format,
   lint, tests, builds) and fix failures before asking for review.
2. **Brief the reviewer** with: the branch and how to see the diff (`git diff
   HEAD`, untracked files), the plan file and which revisions were supposed to be
   implemented, **what you already verified** (commands and results) so it
   doesn't repeat them, and focus areas (correctness, regressions in existing
   paths, races and failure handling, security, CI config, docs that don't match
   the code). Say "Do NOT modify files". If a long build is running, tell it not
   to run builds that touch the same outputs.
3. **Fix, re-verify, re-review.** For each blocking finding: confirm it, fix it,
   add a test that would have caught it, re-run the affected checks, then send the
   reviewer a short summary of the fixes and ask only for remaining blocking
   issues and regressions. Continue the same reviewer conversation rather than
   starting over.
4. **Stop when** the reviewer reports no blocking issues. If it is still finding
   new blockers after about five rounds, stop and summarize the open disagreement
   for the user instead of looping.
5. **Run the full checks once more** after the last fix; review rounds often
   touch code late.

## Ground rules

- The reviewer reads; you write. Never let it edit files or run commands that
  change the working tree.
- Don't send secrets, credentials, or private data beyond what the review needs.
- A review never replaces tests: every fix it prompts is verified by running code.
- Don't argue the user's decisions through the reviewer; raise real conflicts with
  the user directly.

## Reporting

Tell the user, briefly:

- which model reviewed, and how many rounds it took
- the findings that changed the plan or code (the most important ones in plain
  language), and any you rejected and why
- that the final review reported no blocking issues, or what is still open

When preparing a pull request, mention the independent review in its description
in one sentence (which model, and that it ended with no blocking issues).
