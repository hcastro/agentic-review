# agentic-review

A review loop for coding agents. It takes a change until it is ready to ship, and stops there.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/loop-dark.webp">
  <img src="docs/img/loop-light.webp" alt="The review loop. A change moves through frame, build, gates, snapshot, a review by several lenses in parallel, and a refuter, to a triage step. When nothing blocks it ships with a follow-up list. When a finding blocks, it goes around one ring of fix round, snapshot and fix-check, and returns to triage. The owner sets the goal at the start, decides when the round budget is spent, and approves the release.">
</picture>

You built a change, or an agent built it for you. This skill runs the review. Fresh subagents read a frozen snapshot of the change, each through one lens. A second set of subagents tries to disprove what they found.

The orchestrator decides which findings block release. Reviewers show how someone reaches a failure, what breaks and which release requirement it violates. The implementer repairs proven blockers and checks recurring failures together. Other confirmed findings go on a follow-up list with evidence.

Choose the depth up front. The default budget is one fix round and one fix-check. Your own repair policy takes priority, including an instruction to continue fixing confirmed blockers. Merges, pushes and deployments require your authorization.

## Contents

- [Why it exists](#why-it-exists)
- [How the loop runs](#how-the-loop-runs)
- [Depth](#depth)
- [What blocks a release](#what-blocks-a-release)
- [Independent reviewers](#independent-reviewers)
- [The rules that pick the next step](#the-rules-that-pick-the-next-step)
- [What you get](#what-you-get)
- [Works in any harness](#works-in-any-harness)
- [Install](#install)
- [Use](#use)
- [Cost](#cost)
- [Evidence and limits](#evidence-and-limits)
- [Repository layout](#repository-layout)

## Why it exists

Two measurements shaped the loop.

**Fixing is where new defects come from.** Over four days on one project, with 17 full reviews and 18 checked fix rounds, 95% of targeted findings were fixed. In that same data, 83% of fix rounds introduced at least one new defect. A fix is new code, so it gets checked by reviewers who did not write it.

**Review has a cost that grows with every round.** A later run reviewed a feature that shipped switched off. It took four hours, and 42 findings were fixed. One of them affected the state that was deployed.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/one-in-42-dark.webp">
  <img src="docs/img/one-in-42-light.webp" alt="Forty-two dots, one highlighted. In one review of a feature that shipped switched off, 42 findings were fixed and one of them broke the switched-off state that was deployed. The review took 4 hours, 2 full reviews, 4 fix rounds, 4 fix-checks and 6.3 million subagent tokens.">
</picture>

The other 41 were real defects in a state nobody was shipping yet. They belonged on a list for the day the feature was switched on. The loop now sizes the review before it starts and separates what blocks the release from what can wait.

## How the loop runs

Your agent session is the orchestrator. It writes every prompt, runs the checks itself, and keeps the state on disk. It never edits product code.

| Step | Who | What happens |
|---|---|---|
| Frame | You and the orchestrator | A short brief: what the change does, three to six concrete invariants, the depth, the state that ships and the round budget |
| Build | Implementer | Codex, a subagent in its own worktree, or you. Skipped when the change already exists |
| Gates | Orchestrator | Runs focused checks while building and all required checks on the final candidate |
| Snapshot | Orchestrator | Freezes the tree and the patch. Reviewers never read the live checkout |
| Review | Fresh subagents | One per lens, in parallel: correctness, failure handling, safety and security, tests and design |
| Refute | Fresh subagents | One per finding that needs it. Each tries to disprove one claim from the code |
| Triage | Orchestrator | Verifies the failure, decides severity and records the reason for blocking or deferring it |
| Fix round | Implementer | Fixes the blocking items, each with a test that fails before the fix and passes after |
| Fix-check | Fresh subagents | Rule on each fix and hunt for regressions the fix introduced |
| Ship | You | Approve the merge, push or deploy. You get the follow-up list with the release |

## Depth

A four-line change and a data migration should not get the same review. The depth is picked when the piece is framed and written into the brief.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/depth-dark.webp">
  <img src="docs/img/depth-light.webp" alt="Three depths side by side. Light: the orchestrator reads the diff plus one or two lenses, no refuters, one fix-checker only when a blocker or major was fixed, about 0.3 million subagent tokens and a few minutes. Standard: four lenses, refuters for findings that would block, one fix-checker per eight fixed items plus a regression hunter when shared code changed, about 1 million tokens and about ten minutes. Full: four lenses plus up to two extra, a refuter for every finding that needs one, at least two fix-checkers plus a regression hunter, about 2 million tokens and twenty to thirty minutes.">
</picture>

Start from the lightest depth that fits. Go up one level for each of these: the change touches authorization, delivery, stored data or money, it runs unattended, or it is over about 600 changed lines of source. A feature that ships switched off is reviewed for the switched-off state, which usually means one level lower.

You can ask for a deeper review at any point. The skill never goes deeper without asking.

## What blocks a release

A severity label is a proposal. The orchestrator checks the supported action or runtime event, the observed failure and its impact on a named release requirement. A failing test, a recorded incident or a decisive code path with concrete inputs can supply the evidence. A rare layout issue with limited impact goes on the board. A rare loss of data still blocks. Required checks must pass even when no reviewer found a defect.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/triage-dark.webp">
  <img src="docs/img/triage-light.webp" alt="Where a finding goes. A proposed finding passes three questions. If it does not survive a refuter it is refuted and gets one line in the report. If the change did not introduce it, it goes to the backlog and is shown to the owner. If it does not break the state that ships it is deferred and goes on the follow-up list with a note on when to do it. A finding that passes all three is blocking: it is fixed in the round and then fix-checked.">
</picture>

A few rules keep the fix round small:

- **Deferred findings keep their evidence.** Each gets one line on the follow-up list, with what it affects and when it should be done, such as "before the switch is turned on".
- **Missing-test findings are capped at five.** A tests lens that removes guards one at a time can report every survivor. It is asked for the five that guard an invariant in the state that ships.
- **Review new mechanisms separately.** Give a new process, protocol or authorization path the review its risk warrants. Keep independent work moving.
- **Change the approach on recurrence.** If a repair breaks reconnect while fixing restart, test both cases alongside a normal transfer before editing again. Show the same comparison after fixing the shared cause. Bring the owner in when two requirements genuinely conflict.
- **Review the batch once.** Afterward, check the delta, affected callers and regressions. Reuse passing evidence while its inputs remain valid. Broaden checks for a specific dependency, failure, unresolved risk or requirement. Run the required final suite on the release candidate and respect exact revision and retry rules.

## Independent reviewers

Several review passes are worth more than one only when they are independent. In one study, telling a reviewer that a change was safe cut vulnerability detection by 16 to 93 points.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/independence-dark.webp">
  <img src="docs/img/independence-light.webp" alt="What each reviewer sees. A lens reviewer sees the frozen snapshot and the purpose and invariants, and never sees other reviewers' output, the implementer's report or the build story. A refuter sees the snapshot, the purpose and invariants and the one claim it is testing, and nothing else. A fix-checker sees the snapshot plus the delta, the purpose and invariants, its own items, and the implementer's report with the instruction not to trust it.">
</picture>

- **Fresh subagents only.** Each reviewer, refuter and fix-checker is a new agent. None inherits the session's conversation, and none is reused for a later round.
- **No build story.** Reviewers get the snapshot, a one-paragraph purpose, the invariants and the known issues. They never get the PR description, the commit messages or the orchestrator's opinion.
- **A refuter gets the claim without the argument.** It traces the code path itself. To refute a blocker or major it has to run something and quote the output.
- **Read-only on the code and the machine.** Each agent runs probes in its own cloned copy, kills only processes it started, and removes only paths it created. The bundled scripts enforce this.

## The rules that pick the next step

The log records each decision and its evidence. Use R1–R3 for new events, R7 for rejections and R4–R6 to choose the next step. R8 and R9 govern scheduling.

| # | Signal | Next step |
|---|---|---|
| R1 | You report a problem or a live incident happens | Triage the affected path and preserve unaffected work |
| R2 | A fix causes the opposite failure or the same mechanism fails again after repair | Compare all failures and a normal case together, then change the approach |
| R3 | A fix needs or adds a new mechanism | Review the new mechanism at its own depth and continue independent work |
| R4 | No blocker remains and focused checks pass | Complete required final checks and verify authorized delivery |
| R5 | A proven blocker remains and repairs are authorized | Fix the cause, then verify the delta and affected behavior |
| R6 | A proven blocker remains and a finite budget is exhausted | Keep the release blocked and present options. Skip this rule under continuous repair |
| R7 | The implementer rejected an item | The fix-check judges the rejection |
| R8 | Work competes for one resource | Serialize access to that resource only |
| R9 | Usage is at your reserve threshold | Take the snapshot now and run the review after the window resets |

## What you get

The loop's state lives in files, so a review that runs for days survives a restart or a compacted conversation.

```
<piece>-review/
├── brief.md          purpose, invariants, depth, the state that ships, round budget
├── ledger.json       every finding: severity, blocking, verdicts, status, history
├── log.md            one line per decision, with the rule that fired
├── RESUME.md         what is running now and how to resume it
├── s1/ s2/ …         one frozen snapshot per review and per fix-check
├── prompts/          every prompt sent
└── reports/          every report received
```

After triage, material changes and delivery, you get the installed revision and activation status, what was verified and where, what still fails, and the next action. The report includes evidence for blockers, follow-ups and unresolved decisions. A merge alone says nothing about which build is running.

## Works in any harness

The skill is a folder in the open [Agent Skills](https://agentskills.io/) format: instructions in `SKILL.md`, reference files, and shell scripts. Any agent that reads that format can run the loop.

The loop asks four things of the harness: run shell commands, read and write files, start a fresh agent with a prompt, and wait for several at once. The third is the one that differs between tools, so the skill ships a launcher. `agent.sh` starts one fresh agent as a new process through an agent CLI and saves its final message:

```sh
bash skills/agentic-review/scripts/agent.sh codex prompts/lens-correctness.md reports/lens-correctness.md --dir "$copy"
```

| CLI | Launcher | Status |
|---|---|---|
| Claude Code | `agent.sh claude`, or the built-in Agent tool | Orchestrator in every run in the evidence file. Launcher run end to end |
| Codex CLI | `agent.sh codex` | Implementer in two of the three runs. Launcher run end to end |
| Cursor CLI | `agent.sh cursor` | Launcher run end to end |
| opencode | `agent.sh opencode` | Launch command checked. No completed run yet |
| Anything else | `agent.sh custom` | Set `AGENTIC_REVIEW_AGENT_CMD` to a command that reads the prompt on stdin |

A new process has an empty context, which is what the independence rules ask for. The launcher also makes mixed reviews a one-line change: an orchestrator on one model family can send the second refutation of a serious finding to another family.

The details for each harness are in [harnesses.md](skills/agentic-review/references/harnesses.md).

## Install

The skill is one folder. Copy it into the directory where your agent looks for skills:

```sh
git clone https://github.com/hcastro/agentic-review
cp -R agentic-review/skills/agentic-review <your agent's skills folder>
```

| Agent | Skills folder |
|---|---|
| Codex CLI | `~/.codex/skills/` |
| Claude Code | `~/.claude/skills/` |
| Any other | Wherever it reads [Agent Skills](https://agentskills.io/) from. Check its docs |

A copied skill does not update itself. Pull this repository and copy the folder again before a long review.

The repository is also packaged as a plugin for agents with a plugin marketplace. In Claude Code:

```sh
claude plugin marketplace add hcastro/agentic-review
claude plugin install agentic-review@agentic-review
```

**Requirements:** `git`, a way to start fresh agents (your harness's subagent tool, or `agent.sh` with any agent CLI), and an implementer: Codex CLI, a subagent in its own git worktree, or you. The repository's own checks must be runnable from the session.

## Use

Ask for a review of a change you own:

```
Run the review loop on this branch.
```

```
Light review of my change before I commit.
```

```
Codex finished the upload piece. Review it until it is ready to merge.
```

The skill frames the piece first and confirms the brief with you, unless you have told it to carry on without stopping.

Your own rules win. When your instructions set a depth, a round budget, a worktree location, a usage policy, approval rules or a writing style, the skill follows them.

It is built for changes you own and intend to fix. For a teammate's pull request, or a review with no fixes, use a different tool.

## Cost

Measured in subagent tokens, from the runs in [evidence.md](skills/agentic-review/references/evidence.md):

| Depth | Agents' time | Subagent tokens |
|---|---|---|
| Light | a few minutes | about 0.3M |
| Standard | about 10 minutes | about 1M |
| Full | 20 to 30 minutes | about 2M, plus about 0.5M per fix-check |

The implementer's fix round usually takes longer than the review, and it reruns checks and brings its own regressions. That is the reason one round is the default.

The skill caps itself at about eight concurrent agents and runs one full review at a time. With 16 to 20 agents on one machine, over 100 test runs timed out from load alone.

## Evidence and limits

Every rule in the skill points at a measurement. They come from three runs of the loop and from published studies, and all of them are written up in [evidence.md](skills/agentic-review/references/evidence.md). The sample sizes are small, so treat the thresholds as starting points.

| Finding | Where it shows up in the loop |
|---|---|
| 83% of fix rounds introduced at least one regression | Every fix round is followed by a fix-check |
| Refuters that only read the code refuted 26% of findings. Refuters that ran code refuted 7% | Refuting a blocker or major requires an executed check |
| Defects found by several lenses were major or worse 68% of the time, against 25% for a single lens | Lens agreement feeds triage |
| Confirmed findings per review stayed between 7 and 19 across a 39-fold range of change size | Large changes are split before review |
| 42 findings fixed, 1 affected the shipped state | The blocking rule and the round budget |

The loop also misses things. Four defects reached the owner within about 36 hours of reviewed code merging: an operating-system privacy rule on the deployed machine, a missing request timeout that two reviews did not raise, a UI that matched the brief and missed the approved prototype, and a test run that broke a shared live directory. Operating-system permissions, network rules and real devices are invisible to a read of the tree. For an unattended service, add a deployed smoke test as its own check.

## Repository layout

```
skills/agentic-review/
├── SKILL.md              the loop, the roles and the decision rules
├── references/
│   ├── prompts.md        templates for the brief, lenses, refuter, fix and fix-check
│   ├── ledger.md         the ledger schema and statuses
│   ├── harnesses.md      how each harness starts agents, pauses and finds your rules
│   └── evidence.md       the measurements behind each rule
└── scripts/
    ├── snapshot.sh       freeze a checkout without touching it
    ├── scratch.sh        give one agent a cloned, runnable copy
    ├── agent.sh          start one fresh agent through any agent CLI
    ├── mutate.sh         break lines one at a time and report what the tests catch
    ├── fakebin.sh        fake clipboard tools for probes
    ├── fake-tool.sh      a fake git or delta that records the processes it starts
    └── kill-recorded.sh  kill only those recorded processes
docs/
├── diagrams/             the figures' source and the script that renders them
└── img/                  the rendered figures, light and dark
```

To re-render the figures after editing `docs/diagrams/diagrams.html`:

```sh
NODE_PATH="$(npm root -g)" node docs/diagrams/render.cjs
```

## License

MIT
