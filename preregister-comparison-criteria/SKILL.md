---
name: preregister-comparison-criteria
description: Fix the period and criteria before running comparison research whose conclusion can be moved by how the data is cut, and announce it on the spot if the framing starts to drift. Use for comparisons of returns, benchmarks, before/after measurements, A/B results, or statistics quoted from different sources. Numbers and counts come only from actual results, never from an estimate by eye.
license: MIT
---

# Preregister comparison criteria

A comparison's conclusion can be decided before the analysis starts — by the window, the population, the metric, or the baseline someone happens to pick. If the pick happens after the results are visible, the conclusion is quietly reverse-engineered, usually without anyone intending it. Fix the frame first, while the answer is still unknown.

## Decide whether this applies

- Apply it when the conclusion could change with the cut: the time window, the population, the metric, the baseline, the inclusion rules.
- Typical cases: investment returns, product benchmarks, before/after measurements, A/B results, statistics quoted from different sources.
- Skip it for a single factual lookup or a calculation with one settled definition. There is no framing to fix.

## Fix the frame before looking

- State the period and criteria before inspecting the results: what is compared, over what window, by what metric, against what baseline, and which observations are included or excluded when relevant.
- The criteria do not have to be perfect. Their job is to exist before the answer is known, so the outcome cannot steer the choice.
- Run the comparison inside the fixed frame, and report the frame alongside the conclusion, so anyone can re-run the same period and criteria and check whether the conclusion holds.
- If relevant results are already visible when the work starts, label the comparison as post hoc or exploratory.

## If the framing starts to drift

- When the work drifts toward hunting for a window or a cut that makes the conclusion come out a particular way, say so on the spot. Do not continue quietly.
- Changing the frame is allowed; changing it silently is not. Announce the change and its reason to the requester before restarting the comparison. If relevant results have already been seen, label the comparison as post hoc or exploratory, not preregistered, even if no prior frame has been established. Preserve the distinction between the original and revised frames.
- Never present results gathered under a changed frame as if they came from the original one.
- If no requester is present to announce to, as in an autonomous run, record the drift, the change, and its reason in the deliverable instead.

## Numbers only from actual results

- Report empirical numbers and counts only from actual results or calculations based on them. Never estimate a count by eye or from a partial glance. Clearly distinguish predefined numerical criteria from observed results.
- If the full set cannot be enumerated, say what was actually checked and mark the number as partial, instead of rounding it into a fact.

## Watch for these failure modes

- Choosing the window that "looks natural" after seeing which windows exist, and letting the conclusion follow the choice.
- Adjusting the criteria after inspecting the results, to favor a preferred outcome.
- Quietly widening or narrowing the population until the conclusion improves.
- Reporting an eyeballed count as a measured one.
