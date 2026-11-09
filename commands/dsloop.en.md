---
description: DeepSeek V4 Pro runs /wheel for existing solutions, then plans → main session rules → deep executes → Pro audits and post-mortems → rulings feed the next round; gate mechanically decides convergence
argument-hint: "<plan or goal file> [--repo <path>] [--max-rounds N]"
---

Goal: $ARGUMENTS

## 1. Roles

- Pro (DeepSeek V4 Pro, `opencode-go/deepseek-v4-pro`, opencode-go subscription): **plans** (writes work orders) and **audits**. Before planning it runs wheel to find existing methods and resources instead of building from scratch.
- Main session: rules on work orders and audit findings, reruns acceptance itself. **Writes neither product code nor work orders** (sole exception: the last attempt in section 4 after two failures); returns a substandard work order to Pro with reasons.
- deep: executes via `deep-run <workorder.md> <worktree>` (bare name, in the background).
- Second model: audit-devil with `--preset deepseek` by default (the same Pro model) — audits, post-mortems, proposes optimisations.
- Without `--repo`, ask `git rev-parse --show-toplevel`; `--max-rounds` defaults to 6.

## 1.5 Saving Pro tokens (Pro draws on subscription quota; whatever the main session or a script can do first stays off Pro)

- The main session runs `wheel_registry.py find` first: if a `[有效]` (valid) card exists, paste it into the prompt and tell Pro to cite it without re-searching.
- The planning prompt is self-contained: one-line goal, last round's accepted items verbatim, paths plus line ranges of the relevant files, the test commands used for acceptance. Explicitly limit Pro to the listed ranges: no repo-wide scan, no test runs.
- When returning a work order, send only which sections fail and why; Pro edits those sections instead of rewriting the whole order.
- Audit bundles hold only this round's diff and the files it directly calls, never whole directories; `--note` lists only the review focus.
- Send spec reviews only when step 2's triggers apply; anything checkable mechanically (lint, exit code, mutation) never goes to Pro.

## 2. Every round

1. Pro plans and writes the work order `.audit-devil/<round>.md` (four sections: task / acceptance [one command per line, exit 0 to pass] / do-not-touch / forbidden; first line `輪子：` = the first line of the wheel card):
   ```bash
   opencode run -m opencode-go/deepseek-v4-pro --auto --dir <repo>/.audit-devil \
     "Working repo (read-only reference): <repo>. First run wheel per ~/dev/wheel/skills/wheel/SKILL.md (installed tools, official docs, community, mature packages; without SKILL.md at least check installed tools and the repo's existing scripts / tests / CI list) and put the wheel card in the work order; then write <repo>/.audit-devil/<round>.md from the goal, last round's rulings and the ledger. Write only the work order; do not change product code or commit." \
     < /dev/null > /tmp/pro-plan-<round>.log 2>&1
   ```
   The main session checks only: was the wheel card actually researched (not training-data recall), can the acceptance fail, does the scope stay in bounds. If not → send Pro back with reasons (does not count as a round).
2. `deep-lint <workorder>`; fix the work order rather than dispatching a failing one.
   - **Rule before dispatch**: if the work order touches locks, dedup, state machines, fault injection or outbound sends, send it for spec review first (does not count as a round):
     ```bash
     audit-devil bundle --root <repo> --file <workorder> --file <relevant live code…> --preset deepseek \
       --note "<spec only: repeated runs, missing preconditions, can the tests reach the branch>" --id spec-<round>
     audit-devil send <bundle> && audit-devil check <bundle>
     ```
     Rule on every item in `verdict.md`, then run `audit-devil gate <bundle>` (no `--ledger`, not counted toward convergence). Exit 3 = rulings incomplete, **do not proceed to step 3**; accepted items go back to Pro to fold into the work order, rerun `deep-lint` before dispatch.
3. Open a worktree off main: `git worktree add <worktree> -b loop/<n> main`.
4. `deep-run <workorder.md> <worktree>` in the background; collect when it exits.
5. The main session reruns `wo-verify <workorder>` inside the worktree itself; on failure hand the failure output to Pro for the next fix-up work order, back to step 1.
6. Pass: `git merge --ff-only` into the main repo, rerun `wo-verify <workorder>` there.
7. Send for audit:
   ```bash
   audit-devil bundle --root <repo> --diff <this round's range> --preset deepseek \
     --note "<goal, last round's rulings, ask it to post-mortem prior must-fixes and propose optimisations>"
   audit-devil send <bundle>
   audit-devil check <bundle>     # exit 1: reject every fabricated finding
   ```
8. Rule on every finding in `<bundle>/verdict.md` (`decision:` = accept / reject / defer; reject and defer need `reason:`).
9. `audit-devil gate <bundle> --ledger <repo>/.audit-devil/loop.tsv`, then follow section 3.

## 3. By gate exit code

| exit | meaning | action |
| --- | --- | --- |
| 0 | converged, no accept | run final acceptance; commit / push as the user directs |
| 10 | accepts remain | Pro turns accepted items into the next fix-up work order, back to step 1 (Pro re-plans) |
| 3 | undecided or missing reason | fill in `verdict.md`, rerun gate |
| 4 | accept count flat for 3 rounds | **stop guessing**: take section 4's last attempt |

## 4. Hard rules

- Same item failing twice → last attempt: the main session runs `/wheel` itself for a different method, rewrites the work order itself, dispatches deep **once**, reruns acceptance itself. Still failing → **stop** and write a summary (goal, each round's approach and verbatim failures, root-cause judgement, remaining gaps, suggested next step); dispatch no further executors.
- Pro plans the fix, the main session rules; the main session may send it back rather than accept it wholesale.
- Never loosen an existing assertion in acceptance.
- Mutation check: remove this round's fix and its test must fail.
- At `--max-rounds` stop and report the remaining items and the last ledger round.

## 5. Wrap-up

- One line of conclusion (converged / cap reached / changed method).
- Per-round high / accept trend: `cat <repo>/.audit-devil/loop.tsv`.
- Options: where the defer items went, whether another round is worth it.
