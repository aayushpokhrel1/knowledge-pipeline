---
description: Sweep a project's docs for stale claims, route each fact to one home, and cut bloat
---

Sweep the docs in this project. **"Update the docs" means making them TRUE and keeping each fact
in ONE place**, never appending what shipped under what was already there. Sweep all of them,
not the file you happen to have open.

**First, check `.claude/commands/` for a sweep command belonging to this repo**, such as
`/update-docs-<project>`. If there is one, FOLLOW IT instead of this file: it will carry the
repo's real verify commands, deploy checks and file routing, and this file's generic steps can
get those wrong rather than merely leave them out.

Do not assume a project command of the same name takes precedence. It does not: when a repo and
this file both defined `update-docs`, **this user-level one loaded and the repo's never did**,
which is why repo-specific sweeps are named for their project. Read the directory rather than
reasoning about precedence.

## 1. Learn this repo's own rules before touching anything

Read `CLAUDE.md` / `AGENTS.md` at the root if they exist. A repo that states where things are
written down has already made these decisions, and that file wins over the defaults below.

## 2. Measure every number. Never copy one from a doc

A number nobody re-measured is the most common stale claim in any repo. Find and run this
project's own verify command (`package.json` scripts, `Makefile`, `justfile`, CI config), then
correct every doc that disagrees with what you just saw:

- test count and file count, from a real run rather than from the last doc that mentioned them
- the current version / tag / migration / schema number, from the source of truth
- head commit, and whether it is pushed: `git log --oneline -1`,
  `git log --oneline origin/HEAD..HEAD`
- what is actually deployed, if the project can report it (a version endpoint, a health route,
  `wrangler deployments list`, `vercel ls`, a dashboard)
- anything a doc states as a count: tables, endpoints, services, feature flags

## 3. Route each fact to its ONE home, by REACH

Defaults, adapted to whatever the repo already uses:

| Fact | Home |
| --- | --- |
| What it is, the stack, the map of the other docs | `README.md` |
| Product truth: audience, decisions, roadmap, what is deferred **and why** | `PRODUCT.md` |
| The visual system | `DESIGN.md` |
| Run, verify, CI, deploy, secrets, monitoring, env traps, landmines | `docs/OPERATIONS.md` |
| The design of one feature, written before building it | a specs directory |
| **A rule about specific code** | **a comment AT that code** |
| **A lesson that would change how I work on a DIFFERENT project** | **the Obsidian vault** |
| Current state: commit, versions, counts, what is half-done, what is next | the handover, if any |
| A dated narrative of what was done today | **nowhere.** `git log` holds it, in more detail |

Two rules that decide most cases:

- **A rule about specific code goes in a comment at that code**, which is the most reliable form
  by a distance, because you cannot edit the function without reading it. A prose doc elsewhere
  is the least reliable, because nobody re-reads it.
- **Do not create a `LESSONS.md`.** It was tried and deleted the same day on another project:
  every entry was a third copy, since the code-specific ones were comments at the code and the
  generalisable ones were in the vault, and two stores of one fact drift. If the repo already
  has one, do not grow it; move its entries to their real homes as you touch them.

**Move, do not copy.** If a fact is in two docs, delete it from the one that is not its home and
leave a pointer only where a reader would otherwise not find it.

## 4. Hunt the bloat specifically

- **The handover file.** It holds current state ONLY. If it has grown sections of narrative,
  that is the bloat: cut it and let `git log` hold it. On one project it reached 1,365 lines and
  began contradicting itself, and a superseded line in it caused real wrong work. If this repo
  has a line-budget test for it, let that decide; **when such a test goes red, move content to
  its home rather than raising the budget.**
- **The same explanation told twice.** Take a distinctive phrase from any long explanation and
  grep every doc for it: `grep -rn "<phrase>" *.md docs/`
- **The same thing described twice inside ONE file.**
- **A doc restating a rule that already has a code comment and a test.** The comment and the
  test are the real homes; the prose copy is the one that goes stale.
- **"Still open" items that are closed, and closed items still written as open.** Check against
  the code, not against another doc.

## 5. Verify any claim you keep

**If a doc asserts something checkable, check it in this sweep.** On one project, three claims
were false while being repeated in two files each, and every one fell to a single command: a
document described as unfinished was finished, a commit described as exposing data exposed none,
and a rule described as "pinned by a test" had no test. A sentence that survives a sweep
unverified is how the next session gets it wrong.

When a claim turns out false, **correct it where it sits**. Do not add a newer note underneath,
because the next reader may hit the old line first.

**Check the `## Phase` line in the root `CLAUDE.md`.** The line's grammar is
`<word> (since YYYY-MM-DD): <optional note>`, with the word one of `idea spec building testing
shipped parked`. `delegate advise` and wipboard read this line, so a missing or stale one gives
wrong advice and a wrong board.

- **Missing or malformed:** work out the phase from the repo (handover, recent commits, open
  work), propose one line to the user, and add it as a `## Phase` section under the title only
  after they say yes.
- **Present but the project has moved on:** propose the new word with today's date, and rewrite
  the line only after they say yes.

Never write or change the line without asking: the phase is the user's call.

## 6. Report, then commit

Say plainly what was stale, what moved, what was cut, and what you verified. Commit the tracked
docs. Mind what is gitignored: a gitignored doc with a canonical copy elsewhere (a vault, a
wiki) needs that copy updated too, and for the Obsidian vault write the note to a file first,
then append it with `python ~/.claude/bin/vault-note.py <Project> <file>` (installed by this
repo's scaffold installer). Note content never reaches a command line, because a shell executes
the backticks in it.

Finally, consider whether the sweep found a failure mode worth a mechanical defence: a test, a
CI check, a grep, or a comment you cannot avoid. **Prefer that over writing a paragraph asking
future readers to be careful**. On every project where this has come up, the rule was already
written down somewhere before it was broken.
