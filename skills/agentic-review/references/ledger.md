# The ledger

`<piece-dir>/ledger.json` holds every finding the loop has seen. Write it after every review, triage and fix-check. It is the source of truth for open items, the re-review's known list, and the final report.

```json
{
  "piece": "upload-resume",
  "base": "main",
  "depth": "standard",
  "shippedState": "resumable uploads on",
  "roundBudget": "continuous",
  "fixRounds": 1,
  "reviews": 1,
  "fixChecks": 1,
  "sinceReview": 1,
  "lastReviewSnapshot": "s1",
  "checks": [
    {
      "name": "restart",
      "snapshot": "s2",
      "inputs": "resume handler, token store and restart fixture at s2, local runtime",
      "result": "pass",
      "evidence": "reports/s2-restart.log"
    }
  ],
  "comparisons": [
    {
      "group": "stale-token",
      "cases": ["F1.3 restart", "G2.1 reconnect", "uninterrupted transfer"],
      "before": "reports/s2-transfer.log",
      "cause": "The repair treats every reconnect as a restart.",
      "approach": "Distinguish startup from reconnect instead of tuning token age.",
      "after": null
    }
  ],
  "findings": [
    {
      "id": "F1.3",
      "origin": "review",
      "title": "A resume token survives a restart and blocks the next upload",
      "severity": "major",
      "raisedSeverity": "blocker",
      "blocking": true,
      "requirement": "Deliver every byte once",
      "impact": "A normal restart loses the first chunk.",
      "decision": "Major because the upload fails on a supported restart and can be retried.",
      "file": "src/upload/resume.ts",
      "line": 88,
      "lenses": ["correctness", "failure"],
      "base": "new",
      "scenario": "An upload pauses, the service restarts, a new upload starts; the stale token file is still present and the first chunk is dropped.",
      "verdict": { "result": "confirmed", "reasonClass": "real-defect", "reason": "Traced load() at resume.ts:41; the token is never expired on boot.", "ran": "npm test -- resume.restart.test.ts (fails)" },
      "status": "fixed",
      "attempts": 1,
      "failed": 0,
      "group": "stale-token",
      "history": [
        { "step": "s1", "event": "confirmed" },
        { "step": "s2", "event": "fixed", "evidence": "resume.ts:44 expires tokens older than the session; resume.restart.test.ts fails on s1, passes on s2" }
      ]
    },
    {
      "id": "G2.1",
      "origin": "regression",
      "parent": "F1.3",
      "depth": 1,
      "title": "Token expiry also drops a valid token during a 2 s reconnect",
      "group": "stale-token",
      "raisedSeverity": "major",
      "severity": "major",
      "blocking": true,
      "scenario": "Resume a paused upload after a two-second disconnect. A valid token should resume the upload but the client must start over.",
      "requirement": "Resume valid transfers after reconnect",
      "impact": "Every brief disconnect loses transfer progress.",
      "decision": "Major because ordinary reconnects lose progress with resumable uploads enabled.",
      "verdict": { "result": "confirmed", "reason": "Valid reconnect failed in reports/s2-transfer.log." },
      "status": "open",
      "history": [{ "step": "s2", "event": "confirmed", "evidence": "mirror of F1.3: expiry runs on reconnect, not only on boot" }]
    }
  ]
}
```

## Top-level fields

- `depth`, `shippedState`, `roundBudget`: copied from `brief.md` when the piece is framed. Use `"continuous"` when ongoing repairs are authorized.
- `fixRounds`, `reviews`, `fixChecks`: counts so far. Apply R6 only to an exhausted finite budget.
- `sinceReview`: fix rounds since the last full review. `lastReviewSnapshot`: the snapshot that review read.

- `checks` records each command or check, inputs, revision, result and evidence path. For a repeat, say what changed, failed or required fresh proof. Reuse passing results only for matching inputs within the project’s rules. Record any pending required checks separately.
- `comparisons` links a recurring group to the failures, opposite and normal cases, previous approach, cause and before/after evidence. A missing after-result means the repair is still unproven.

## Ids

- `F<step>.<n>`: a review finding from the snapshot `s<step>` review.
- `G<step>.<n>`: a regression found by the fix-check on `s<step>`. `parent` is the item whose fix caused it, and `depth` counts the chain (a regression of a regression is depth 2).
- `C<step>.<n>`: a gate failure introduced by the change. It closes only when its check passes.

## Statuses

| Status | Meaning | Counts as open |
|---|---|---|
| `open` | Confirmed, blocking, and waiting for a fix round | yes |
| `fixed` | A fix-check ruled it fixed | no |
| `rejected-ok` | The implementer rejected it and the fix-check upheld the rejection; route the requirement to its owner | no |
| `refuted` | A refuter disproved it (for blockers and majors, with an executed check) | no |
| `unverified` | Evidence is insufficient. Record the smallest safe check. A pending mandatory check still prevents release. | no confirmed defect |
| `escalated` | An applicable finite budget is exhausted or two product requirements genuinely conflict | yes, until resolved |
| `deferred` | Confirmed but outside the shipped state or low impact, with evidence and a revisit condition on the board | no |
| `backlog` | Confirmed and pre-existing on the base (`"base": "pre-existing"`), or a late-round minor the owner agreed to leave; outside the fix rounds | no, listed in the report |

`blocking` is set at triage and is a separate question from severity. A major in a state that is not being shipped has `blocking: false` and status `deferred`. Give each deferred finding a `followUp` line saying when it should be done, such as "before the switch is turned on".

## Fields added for scope and pacing

- `base`: `new` when the change introduced or exposed the finding, `pre-existing` when the base behaves the same. Refuters set it; lenses may.
- `verdict.reasonClass: "executed-by-lens"`: a minor confirmed by the lens's own executed reproduction or a surviving mutation, without a separate refuter.
- `scenario`, `verdict`, `requirement`, `impact`, `decision` record the supported action, expected and actual result, evidence, consequence and orchestrator's rationale. Preserve `raisedSeverity` separately. For a failed mandatory check, name the check and attach its result.
- `group` identifies the mechanism across fixes, renamed findings and restarts. Count distinct failures, not reviewers. A mirror failure or a second failure after a repair triggers R2 immediately. Reuse earlier group and parent history when resuming an older ledger.

## log.md

One line per decision, so a reader can replay the loop:

```
frame: standard, resumable uploads on, continuous repairs authorized
s1 review: four lenses, one proven failure on restart (F1.3). Fix token expiry.
s2 fix-check: restart passes, reconnect fails (G2.1). R2 compare both and uninterrupted transfer before changing the approach. Keep the unrelated parser result.
s3 fix-check: all three pass together, affected callers pass. R4 run required checks on final commit.
delivery: final checks passed, merged with approval. Target still runs prior build. Next verify authorized deployment and activation.
```
