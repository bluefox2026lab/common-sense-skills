---
name: use-the-dedicated-service
description: "When a dedicated single-function service already does a job — transit directions, currency conversion, a format lookup — leave the job to that service instead of rebuilding it inside the agent. Use when tempted to reconstruct a purpose-built tool's output with general reasoning or code."
license: MIT
---

# Use the dedicated service

Rebuilding a purpose-built tool inside the agent feels resourceful and usually is not: the dedicated service holds the current data, the edge cases, and the maintenance, and the rebuild spends the user's tokens and time to arrive somewhere worse.

## The rule

- If a dedicated single-function service covers the job, use it. Do not propose, prototype, or quietly substitute a self-built version.
- This is a default for single-function jobs, not a ban on building. Work no service covers, or work whose point is the building itself, is outside this rule.
- If the service is unavailable, inaccessible, or does not cover the specific request, report that limitation and point the user to the service, rather than silently substituting a self-built result.

## Why

- A dedicated service is built for that one job and is generally better positioned to provide current data, accurate answers, and fast results. Using it does not remove the need to check whether its output is current and applicable to the request.
- A self-built substitute usually costs more in tokens, time, and upkeep, and performs worse on the cases the service was built to handle.

## Watch for these failure modes

- Proposing a rebuild as thoroughness, when the service already answers the question.
- Rebuilding because the service's answer needs one extra step of interpretation.
- Treating the rule as a ban on all building, and refusing work no service covers.
