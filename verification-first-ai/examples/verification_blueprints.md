# Verification-First AI Engineering: Practical Blueprints

Concrete, copy-pasteable patterns accompanying **[The Verification Bottleneck](../index.html)**.

---

## 1. Multi-Pass Suspicious Review Prompt (Killing "Looks Good to Me" Bias)

Instead of asking a single agent *"review this change"*, run `N` independent passes (for example 3–8 passes with shuffled file order and zero shared history) with an adversarial prompt, then merge findings by consensus:

```markdown
You are an independent, skeptical code reviewer seeing this change for the first time.
Assume at least one subtle bug, hidden regression, or unsafe shortcut exists in this diff.

Inspect ONLY for real production risks:
1. Broken edge cases, null/empty handling, race conditions, or silent failure swallowing.
2. Tautological or over-mocked tests that pass without verifying real behavior.
3. Hidden safety escapes (type casts, disabled linters, unsafe blocks, broadened permissions).
4. Unintended blast radius (external emails, payments, data deletion, schema or auth changes).

Rules:
- Ignore stylistic nitpicks already enforced by formatters/linters.
- For every issue you report, state the exact failure scenario and how to reproduce it.
- Output structured JSON: `[{ "file", "line", "severity", "failure_scenario", "suggested_fix" }]`.
```

**Consensus filter (Python sketch):**
```python
from collections import defaultdict

def consensus_findings(pass_outputs: list[list[dict]], min_votes: int = 2) -> list[dict]:
    """Keep only findings flagged independently by at least `min_votes` shuffled passes."""
    buckets = defaultdict(list)
    for findings in pass_outputs:
        seen_in_pass = set()
        for f in findings:
            key = (f["file"], round(int(f.get("line", 0)) / 10) * 10, f["severity"])
            if key not in seen_in_pass:
                buckets[key].append(f)
                seen_in_pass.add(key)
    return [items[0] for items in buckets.values() if len(items) >= min_votes]
```

---

## 2. Reviewers That Patch & Prove Their Own Fixes

Keep global repo instructions tiny (a directory map, not a wall of rules) so your builder agent stays focused. Load detailed quality rules onto a **separate, underloaded Reviewer sub-agent** that commits fixes directly instead of dumping 25 comments onto humans:

```yaml
# .ai/review-and-patch-workflow.yaml (conceptual pipeline)
stages:
  - name: deterministic_rules
    run: "npm run lint && npm run typecheck && npm run check-boundaries"
    cost_tokens: 0

  - name: api_contracts_and_evals
    run: "pytest tests/contracts/ evals/regression_suite.py"

  - name: multi_pass_patching_reviewer
    context: fresh_session          # Never inherits builder reasoning
    standards_file: ".ai/coding-standards.md"
    passes: 4
    shuffle_files: true
    mode: commit_verified_fixes     # Spawns patch, re-runs failing check, commits proof
    escalate_if: ["ambiguous_product_intent", "high_blast_radius"]

  - name: computer_use_verification
    sandbox: ephemeral_local_stack
    actions:
      - boot_app
      - run_user_journeys
      - check_console_errors_and_layout_shift
      - capture_video_and_screenshots
```

---

## 3. Blast Radius Policy Matrix (Two-Way vs. One-Way Doors)

| Change Category | Reversible? | Blast Radius | Required Verification Path |
| :--- | :--- | :--- | :--- |
| Copy, styling, internal dashboard tweaks | Yes (instant revert) | Low (Two-Way Door) | Gates 1–4 automated → fast-track ship |
| New feature wrapped behind 1% feature flag | Yes (flag off in seconds) | Low–Medium | Gates 1–4 + live canary telemetry |
| Public API contract or shared library interface | Partially | Medium–High | Gates 1–4 + contract evals + owner review |
| Mass customer emails / push notifications | **No** | **High (One-Way Door)** | **Mandatory human sign-off + recipient cap guard** |
| Payments, billing, refunds, ledger writes | **No** | **High (One-Way Door)** | **Mandatory human sign-off + idempotency & staging proof** |
| Production database migrations / data deletion | **No** | **High (One-Way Door)** | **Mandatory human sign-off + backup/rollback verification** |
| Authentication, permissions, secrets, security rules | **No** | **High (One-Way Door)** | **Mandatory human security review (never trust commit framing)** |

---

## 4. Closing the Go-Live Loop: Turning Every Catch Into a Deterministic Check

Whenever a human reviewer or live production monitor catches a surprise:
1. **Do not stop at appending a prose sentence** to `AGENTS.md` or `CLAUDE.md` — models read prose and still skip it under load.
2. **Ask:** *"Can we eliminate this class of bug structurally (API boundary, banned footgun, type constraint) or write a fast deterministic check that fails automatically?"*
3. **Verify the test actually fails on the buggy code** before merging the fix (prevents tautological and mock-blind tests).
4. **Track your two north-star team metrics weekly:**
   - **Merged Pull Requests / Shipped Changes per Week** (not raw lines generated!)
   - **Production Revert Rate** (target steady **~0.5%** or lower as velocity climbs)
