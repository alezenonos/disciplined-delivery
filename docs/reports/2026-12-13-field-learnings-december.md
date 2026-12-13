# Report: Field learnings, November to December

| | |
|---|---|
| Date created | 2026-12-13 |
| Last edited | 2026-12-13 |
| Author | Claude Opus 5.5 (Claude Code) |
| Human partner | the maintainer |
| Status | Complete as a record; the skill-text changes it proposes are not made (see Outstanding) |
| Related | `skills/disciplined-delivery/SKILL.md`, `references/gates.md`, `references/evidence.md`; the earlier folds the July and October 2026 reports in `docs/reports/` |

## Task

> "Update our disciplined delivery repo with our learnings and best practices. Keep names
> abstract: nothing about any project, only best practices and ways of working."

Restated: record what six more weeks of field use taught, in terms any repo can use, and say
which of it should become skill text.

## Context

The October fold put the measurement norms, clean-checkout verification, guard enumeration and
the shipped assets into the skill. Since then the same way of working ran through a production
release of an LLM-backed assistant: several releases, paid behavioural runs before each, and a
full read-through of every answer after one of them. Most of what that taught is already in the
skill. This report records only what is **not**, checked by searching `skills/` for each item
before writing it down.

Each item below states the rule, then why: the incident that earned it, with names removed.

## The learnings

### A. Figures and answers (LLM apps)

1. **The model reads; code computes.** Any figure an answer needs that can be computed from a
   tool result is computed in code before the model sees it, and placed where any size cap
   cannot cut it. The model reads and explains; it does not count, add up, subtract, pick the
   largest of a list, or read one point off a long series.
   *Why:* a review of about 2,400 figures in released answers found three inconsistent with the
   data, and all three were the model doing one of those things (one figure the size cap had
   removed before the model saw it; two values read from the wrong point of a series). No prompt
   rule reaches them. Later, when the model added up per-category counts itself, half its totals
   were wrong; once code added them, every total matched.
2. **Three layers for figures, used together.** (a) Compute known figures in the tool result.
   (b) Give the model a calculator-style tool for arithmetic nobody foresaw. (c) Before an answer
   is shown, check its figures against the tool results and catch one that is not there.
   *Why:* (a) only covers the figures someone thought of; (b) only helps when the model chooses
   to use it; (c) is the only layer that sees the answer actually written.
3. **Read every answer after a release, not only the metrics.** Have reviewers read all answers
   of the release runs against the full tool results, and replay recorded calls when the archive
   truncates them.
   *Why:* the release checks were green, and the read-through still found wrong comparisons,
   miscopied identifiers in long lists, one figure with four different values depending on the
   call, and leaked internal thresholds. None was visible to a pass/fail check.
4. **Archive the full tool result, or say you cannot check.** A run archive that keeps only the
   first N characters of each tool result cannot support a claim that an answer matches its data.
   *Why:* three quarters of the figures one reviewer met could not be checked from the archive.
5. **"Answered" must say what the answer had to work with.** A turn in which every tool call
   failed is not the same as a turn with data, even though the model replied politely. Report
   such turns separately, by question.
   *Why:* a release check printed "66 of 66 answered" for a run in which seven turns got no data
   (the test server returned errors); the release went ahead on it. One test question fails its
   call on purpose, which is why the count names the questions.

### B. Proof and evidence

6. **Show new tests red on the base, with the reason, then green.** In the PR: run the new tests
   on the base branch's code, say how many fail and why each one fails, then show them passing
   with the change, and show the behaviour before and after on the real thing. A new test that
   already passes on the base is labelled a guard against over-counting, not proof of the fix.
   *Why:* a test that fails for the wrong reason (an import error, a typo) looks the same as a
   real red in a summary line; the reason is the evidence.
7. **State must survive every terminal path.** Anything a turn or job records (a reason, a
   measurement, a flag) is attached on success, error, stop and timeout alike, and a test covers
   each exit.
   *Why:* state attached only to the success event was lost on the other exits three times in
   one week, and each time the loss made the result look better than it was.

### C. Working safely with git, CI and long runs

8. **Check the PR is still open before pushing to it**, literally:
   `gh pr view N --json state -q .state | grep -qx OPEN && git push`.
   *Why:* the maintainer merges while the agent works; three pushes landed on merged branches and
   reached nobody.
9. **Never switch branches, pull or edit in a checkout a running job uses** (a paid run, a local
   CI run that will post a status). Use a separate worktree for concurrent work.
   *Why:* one switch broke a pre-registered run; another made a CI status describe code that was
   not the commit.
10. **Give each worktree its own environment.** A worktree that shares the main checkout's
    virtual environment can repoint its editable install at the worktree, so the main checkout
    silently runs the worktree's code.
11. **Start background jobs with SIGINT reset.** A job launched in the background inherits
    SIGINT as ignored, and the shell cannot trap it; tests of Ctrl-C handling then fail under the
    launcher only. Launch as `(trap - INT; exec cmd)`.
12. **Never run two full test suites at once** on one machine. Shared ports and CPU produce
    timeouts that look like regressions.
13. **Keep the machine awake for long paid runs, and launch them detached** (`nohup` plus a
    keep-awake wrapper), watching the log rather than holding a timed call open. Before blaming a
    provider for a gap, check the machine's power log.
    *Why:* a laptop slept mid-run and lost a third of the turns; the provider was blamed first.
14. **A local CI that posts a status refuses a dirty tree.** It is right to: a status must
    describe the commit. Run it from a clean worktree of the branch, not by cleaning files you do
    not own.

### D. Reviews and findings

15. **A finding not resolved in the same work becomes an issue**, opened when it is reported,
    with steps to reproduce or investigate, and linked from where it was found.
    *Why:* findings left in chat summaries were lost between sessions.
16. **Answer a finding in its own thread**, with what was verified and the fixing commit. A
    commit alone, or a chat summary, does not close it for the person who raised it.
17. **Cap automated re-reviews** (for example two per PR, a third only if the second raised a
    high-severity finding), and still fix and answer every finding they raise.
    *Why:* each re-review costs time and money and tends to re-raise settled points.
18. **Check the host's patch coverage before calling a PR ready.** Local CI may not compute
    coverage of the changed lines, and code behind an optional extra is uncovered unless a test
    stands in for the extra.

### E. Working with people

19. **One decision per message, in plain words.** Split a complex decision into a first simple
    question; do not stack a second topic on it; name things by what they are, not by internal
    ids or ticket numbers alone.
    *Why:* decisions stacked in one message were answered in part, and the unanswered part was
    later treated as agreed.
20. **Never design a check that needs a person's own credentials** (a personal access token, a
    password). If the only way to verify needs one, say so and find another way.
21. **A network that breaks TLS is a reason to change networks, never to switch verification
    off.** Ask the person to move to another network; do not pass flags that skip certificate
    checks.

## Decisions

| Decision | Options | Chosen | Why | Decided by |
|----------|---------|--------|-----|------------|
| Where these live now | (a) edit `SKILL.md` and the references; (b) a dated report, with skill text proposed | (b) | `CONTRIBUTING.md`: changing a skill's behaviour-shaping wording needs adversarial testing and eval evidence. A report records the learnings now without shipping untested skill text. | Agent, following the repo's rule |
| What to include | everything learned; only what `skills/` does not already say | only the new | The October fold already covers the ten measurement norms, clean-checkout CI, guard enumeration, handoffs that need no command, external writes and backticks in commit messages. Repeating them would make two homes for one rule. | Agent |
| Names | keep incident detail; abstract everything | abstract | The plugin is used on other work; the incident matters, the project does not. | The maintainer |

## Proposed skill-text changes (not made)

Each needs an eval case and a transcript before it ships.

- **`SKILL.md`, new section "Figures in LLM answers"** (or under "Behaviour-shaping changes"):
  learnings 1, 2 and 5, one line each; reasoning in `references/evidence.md` as a new §
  "The model reads; code computes".
- **`SKILL.md` loop step 3 (TDD):** add "show the new tests red on the base with the reason for
  each, then green" (learning 6); `assets/PULL_REQUEST_TEMPLATE.md` "How was it tested?" comment
  to ask for it.
- **`SKILL.md` "Review the whole surface", guard bullet:** add "state attached on every terminal
  path, each with a test" (learning 7).
- **`SKILL.md` "Branch & PR conventions":** learnings 8, 9 and 10 as one bullet "safe git with a
  human who merges"; learning 11 and 12 under "Verify".
- **`SKILL.md` "Receiving review findings":** learnings 15, 16 and 17.
- **`SKILL.md` step 4 (Verify):** learning 18 (patch coverage before "ready").
- **`SKILL.md` "Decisions & docs":** learning 19.
- **`SKILL.md` "Red flags":** "pushing without checking the PR is open"; "a figure the model
  computed that code could have"; "a run reported as answered with every tool call failed";
  "turning off TLS verification to get past an error".
- **`references/gates.md`:** a new § "After a release, read the answers" (learnings 3 and 4)
  with its cost (four reviewers, one afternoon) and what it caught.

## What was done

This report and a `CHANGELOG.md` line. No skill text, asset or test changed.

## Evidence

Each learning was searched for in `skills/` before inclusion (`grep -rli` on its key terms:
computes, terminal path, SIGINT, symlink, one decision, thread, calculator, read-through, failed
tool call); none matched except where noted as already covered.

## Outstanding

- Make the proposed skill-text changes, each with an eval case and a transcript, per
  `CONTRIBUTING.md`.
- Two existing files name or gender the people and project the learnings came from (the October
  fold report, and `references/gates.md` §9). Not changed here; worth a separate small change if
  names are to be abstract throughout.
