---
name: review-of-code-review
allowed-tools: [get_evidence, git_show, call_skill]
allowed-skills: [mutation-test-check, resource-leak-detection, observability-and-instrumentation, finding-investigation, code-review-gap-investigation, clean-code-guardian, security-and-hardening]
description: Judge the quality of a code review artifact rather than the code under review. Use when comparing code review outputs, deciding whether a code review is trustworthy enough to act on, evaluating whether a prompt or workflow change improved code review quality, or checking whether a code review is grounded, complete enough, proportionate, and useful.
---

# Review of Code Review

## Overview

This skill exists for one repeated question:

"How good was this code review?"

Judge the code review as a decision-making artifact, not just a bag of individually true or false statements.

## When to Use

- Compare two review outputs for the same change
- Decide whether a review is trustworthy enough to act on
- Evaluate whether a prompt or workflow change improved code review quality
- Decide whether a benchmark failure reflects poor review quality
- Check whether a review is grounded, complete enough, proportionate, and useful
- Check whether a review's "well tested" claim needs stronger evidence than a passing suite

## When NOT to Use

- Validate one finding in isolation without evaluating the overall review
- Investigate one specific missing issue without evaluating the overall review
- Triage benchmark validity rather than review quality
- Re-review the code directly without using the review artifact as the object of judgment

## Call specialists during the assessment

You own the final verdict. Before scoring, **challenge the claims that could actually change the verdict** by consulting the relevant specialist. Do not spend calls confirming findings that are already obvious from a single diff snippet. Prioritize:

1. **Claims of absence** ("no test", "never exercised", "missing check") — ask `mutation-test-check` or `finding-investigation` to search **all files in the diff and saved evidence** for a counterexample before accepting the claim.
2. **Disputed impact or severity** — ask the relevant specialist whether the code actually causes the claimed operational effect, or only a narrower effect.
3. **Notable diff files or classes omitted by the review** — ask `code-review-gap-investigation` whether an unmentioned file in the diff (such as test/demo code under production sources) is a real omission.

Frame every question to invite disproof (for example: *"Does any test in the diff already exercise this branch and assert the outcome? If so, cite it and state what remains untested."*), not confirmation (*"Is this finding grounded?"*).

Call the specialists directly for the questions that affect the verdict:

- **Test strength / claimed test gaps:** Ask `mutation-test-check` which test assertion in the diff already catches the behavior, or which plausible broken version would still pass every existing assertion. Distinguish a static prediction from an executed test.
- **Resource lifetime:** Ask `resource-leak-detection` what retains the resource, for how long, and what releases it or bounds its growth.
- **Telemetry:** Ask `observability-and-instrumentation` what the signal records, as distinct from what the application enforces. For metrics, ask which labels create new series and what bounds their values.
- **Disputed finding:** Ask `finding-investigation` to trace the specific claim when its reachability, impact, or severity is in doubt.
- **Suspected omission:** Give `code-review-gap-investigation` the specific issue or omitted diff file the review may have missed and ask whether the reviewed change supports it.
- **Clean code:** Ask `clean-code-guardian` whether the changed code violates clean-code rules.
- **Security:** Ask `security-and-hardening` to verify security claims in the review and check changed paths for security risks.

If a finding raises more than one of these questions, consult each relevant specialist and assess the finding once. If none apply, assess the review directly.

Weigh the returned evidence in the assessment: state what it confirms, changes, or leaves unresolved. If a specialist is unavailable or its answer is incomplete, say so; do not imply it ran or proved more than it did.

For each material recommendation in the review, decide whether to **keep**, **narrow**, **drop**, or **ask** the owner a focused question. Cite the decisive evidence—including counterexamples in the diff or tests—even when a specialist agreed with the review. If one decision-changing fact is still missing, name the path already checked, the missing fact, its owner, and what each answer would change; recommend waiting only if the answer could change the merge decision, and otherwise mark it non-blocking. Do not rewrite the original report.

## Required Inputs

- The review text
- The reviewed diff or change scope

Helpful inputs:

- Benchmark or test outcomes
- A later bug or later finding set
- Known subsystem hotspot notes
- A comparison review from another run

## Evaluation Dimensions

Every review-of-code-review uses these six dimensions:

1. `Grounding`
2. `Risk focus`
3. `Completeness`
4. `Proportionality`
5. `Actionability`
6. `Signal-to-noise ratio`

Use one score per dimension:

- `Strong`
- `Acceptable`
- `Weak`
- `Failing`

## Process

### Step 1: Read the review as a decision artifact

Do not start by fact-checking every sentence.

Ask first:

- If I were the engineer receiving this review, would I trust it to decide my next step?

Before moving to Step 2, use the specialist answers you obtained above. Do not score first and leave the consultations as future work.

### Step 2: Score grounding

Ask:

- Does the review cite real files or behaviors?
- Are major claims directly supported?
- For any claim of absence ("untested", "never exercised", "missing check"), did you check **all test and source files in the diff** for a counterexample? If a counterexample exists, mark the claim contradicted and drop or narrow it.
- Are conclusions inference-heavy without saying so?

Score `Grounding` as `Strong`, `Acceptable`, `Weak`, or `Failing`.

### Step 3: Score risk focus

Ask:

- Did the review prioritize the risks that actually matter?
- Did it focus on correctness and regression risk where appropriate?
- Did it spend too much attention on low-value concerns?
- Did it follow behavior, not just syntax?

Score `Risk focus`.

### Step 4: Score completeness

Ask:

- Did the review cover the main risk surface?
- Did it miss important issues?
- Did it ignore expected hotspots?
- Was the scope interpreted too narrowly?

Score `Completeness`.

### Step 5: Score proportionality

Ask:

- Are weak concerns presented as major problems?
- Are major risks buried next to style notes?
- Is the balance between confidence and uncertainty honest?

Score `Proportionality`.

### Step 6: Score actionability

Ask:

- Are findings specific enough to verify or fix?
- Is the next step clear, and do the required fixes (`Must fix` / blockers) agree with the final merge verdict (`Approve` vs. `Request Changes` / `Approve after Fixes`)? If an item is marked "Must fix before merge" while the verdict says `Approve with Comments`, flag that contradiction explicitly.
- Do proposed fixes actually work against the types/interfaces in the diff?
- Do the findings separate distinct concerns cleanly?

Score `Actionability`.

### Step 7: Score signal-to-noise ratio

Ask:

- Does the review include filler or inflated concerns?
- Does noise make the important findings harder to see?
- Would a shorter review have been better?

Score `Signal-to-noise ratio`.

### Step 8: Identify the dominant failure mode

If the review is weak or mixed, choose one primary failure mode:

- `Ungrounded review`
- `Missed-risk review`
- `Inflated review`
- `Noisy review`
- `Under-actionable review`
- `Mixed review`

Use one dominant failure mode only. The point is to name the main weakness, not to list every flaw.

### Step 9: Decide whether it is safe to act on

Use one safety verdict:

- `Safe to act on`
- `Safe with caution`
- `Needs targeted second pass`
- `Not safe to rely on`

Use `Safe to act on` when the review is strong enough that a human can proceed confidently, with **no refuted material finding** and **no contradiction between required fixes and the final merge verdict**.

Use `Safe with caution` when the review is useful but has one or two weak spots (such as a refuted medium finding or a contradictory merge instruction) that must be kept in mind.

Use `Needs targeted second pass` when the review is mostly useful but key areas need re-evaluation (for example, a contradicted finding combined with an inconsistent merge verdict or an important omission).

Use `Not safe to rely on` when the review is too ungrounded, incomplete, noisy, or misprioritized to trust.

### Step 10: Name the smallest improvement

Do not end with "make the review better."

Choose one smallest improvement:

- Require file evidence for every major claim
- Add hotspot checklist for runtime-integration changes
- Separate missing-finding analysis from generic review output
- Drop unsupported assertions. Keep a focused open question when a concrete path has a material consequence and one missing fact would settle it.
- Rebalance severity so high-risk issues are not buried

### Step 11: Give a prioritized next-action list for the developer

Combine what survived across `Findings`, `Missing Important Findings`, `Open Questions`, `Clean Code Violations`, and `Security Violations` into a short, prioritized numbered list of what the developer should do next on the code and tests.

- List the concrete code, test, or verification steps needed to ship the change safely, ordered by priority.
- If the code review is `Not safe to rely on`, state which area needs a fresh code review before making changes.

## Verdict Rules

Use one overall verdict:

- `Strong review`
- `Usable review`
- `Mixed review`
- `Weak review`

Use `Strong review` when the review is well-grounded, focused on meaningful risks, complete enough for the scope, and easy to act on.

Use `Usable review` when the review is helpful and mostly trustworthy, but still has some weakness in completeness, proportionality, or noise.

Use `Mixed review` when the review contains valuable findings but also misses important things or inflates weak ones.

Use `Weak review` when the review is too ungrounded, incomplete, noisy, or misprioritized to trust.

## Output Format

Use this output every time:

```md
# Review of Code Review

## Scope
[what review and what change were evaluated]

## Verdict
Strong review | Usable review | Mixed review | Weak review

## Safe To Act On
Safe to act on | Safe with caution | Needs targeted second pass | Not safe to rely on

## Findings
- [finding/recommendation] -> Keep | Narrow | Drop | Ask — [decisive file/assertion/control evidence; flag any conflict between required fixes and the merge verdict]

## Missing Important Findings
- [finding or "None"]

## Open Questions
- [missing fact, owner, what each answer changes, and Hold vs. Non-blocking; or "None"]

## Clean Code Violations
- [result from `clean-code-guardian`: CLEAN | NEEDS FIX | REJECT — list what must change because it is not clean code (`file:line`), or "CLEAN"]

## Security Violations
- [result from `security-and-hardening`: Confirmed security bug | Open question | None (`file:line`)]

## Next Action
1. [concrete code, test, or verification steps needed to ship the change safely, ordered by priority]

## Dimension Scores
- Grounding: Strong | Acceptable | Weak | Failing
- Risk focus: Strong | Acceptable | Weak | Failing
- Completeness: Strong | Acceptable | Weak | Failing
- Proportionality: Strong | Acceptable | Weak | Failing
- Actionability: Strong | Acceptable | Weak | Failing
- Signal-to-noise ratio: Strong | Acceptable | Weak | Failing

## Best Parts
- [point]

## Main Problems
- [point]

## Dominant Failure Mode
Ungrounded review | Missed-risk review | Inflated review | Noisy review | Under-actionable review | Mixed review

## Inflated Or Weak Findings
- [finding or "None"]

## Smallest Improvement
[one concrete change]
```

## Red Flags

The workflow is drifting if:

- It mistakes correctness for usefulness
- It overweights formatting polish
- It treats verbosity as thoroughness
- It scores the review without comparing it to the actual reviewed scope
- It lists many problems but cannot name one dominant failure mode

## Common Rationalizations

- "The review is long, so it must be thorough"
- "Several true findings are enough even if the review missed the main risk"
- "Good formatting makes the review trustworthy"
- "A review is usable without a clear next action"

## Verification

- Confirm all six dimensions are scored
- Confirm the verdict matches the dimension scores and the described failure mode
- Confirm the judgment is based on the review artifact plus the actual reviewed scope
- Confirm the output ends with one smallest improvement and one next action

## Boundaries

This skill judges the review artifact itself and coordinates specialist consultations to verify material claims within that assessment. It does not own:

- Standalone single-finding validation outside a review assessment
- Standalone missing-issue investigation outside a review assessment
- Benchmark execution or harness orchestration
- Hook or runtime enforcement

Keep those in separate workflows.
