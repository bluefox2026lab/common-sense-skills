---
name: periodic-memory-inspection
description: "Inspect an AI agent's long-term memory store on a fixed cadence: measure its size and growth, and list expired or stale entries, pointer-demotion candidates, and standing rules that may have become shackles. The inspection only measures and reports; it never deletes, compresses, or rewrites memory. Cleanup happens only after the human reads the report and decides."
license: MIT
---

# Periodic memory inspection

Long-term memory grows by accretion. Nothing re-reads it, so stale facts stay in force, dead rules keep binding, and the store quietly bloats until it is too large to load or to trust. A scheduled inspection makes the decay visible while it is still cheap to fix — and keeps the fixing itself under human control.

## Run it on a fixed cadence

- Inspect on a set rhythm (weekly works well) rather than when trouble appears. By the time bloat or staleness is noticed in daily work, it has usually been in force for a while.
- The inspection is a reporting task. Schedule it, run it the same way each time, and deliver the report even when nothing needs action. A quiet period is also a finding.

## Measure and list

- Measure the store's actual size (characters or bytes) and the change since the previous inspection and the one before that. Report measured numbers, not impressions of growth.
- Use the same measurement unit and scope each time. If earlier measurements are unavailable or not comparable, report that limitation and establish a baseline rather than inventing growth figures.
- List candidates in three groups:
  - Expired or stale entries: facts whose date has passed, states that no longer hold, references to finished work.
  - Pointer-demotion candidates: entries whose detail could move to a separate store, leaving only an index line in the main memory.
  - Rules that may have become shackles: standing rules that once helped and now mostly obstruct the work. Judge them by whether they still serve their original purpose, not by whether they are followed.
- Name each candidate concretely enough that the human can decide on it without re-doing the inspection.

## Hold the boundary with cleanup

- The inspection never deletes, compresses, or rewrites memory on its own. Not the obvious cases, not the expired ones, not "just this once".
- Cleanup happens only after the human reads the report and decides what goes. Record the decision, then perform only the explicitly authorized cleanup as a separate operation.
- After the format has run for a while, let the human review whether the inspection itself is useful and in what form. An inspection nobody reads is overhead, not hygiene.
- Keep reports, past measurements, and decision records outside the inspected store.

## Watch for these failure modes

- Letting the inspection quietly become the cleanup, because the candidates looked obvious.
- Reporting growth from memory instead of measuring it.
- Listing candidates so vaguely that every decision needs a second inspection.
- Flagging every old entry as stale: age is a prompt to check, not proof of decay.
- Skipping the report in a quiet period, so the human cannot tell a healthy store from an unrun inspection.
