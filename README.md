# Common-Sense Skills

Skills for AI agents, in two seasons. Season 1 is six verification-first skills. Their shared backbone: **check the actual thing before you assert it or act on it** — an empty search is not proof of absence, a stated count is not the enumerated set, a listed price is not a buyable price, a completion report is not a deliverable. Season 2 adds the disciplines around the work: agreeing on what was asked, fixing the frame before the analysis, keeping long-term memory clean, verifying before claiming done, checking a document against itself, and confirming a change is possible before proposing it.

Each skill is a single `SKILL.md` (Agent Skills format) with no scripts and no dependencies. Install by copying a skill folder into your agent's skills directory, or with the skills CLI:

```
npx skills add <owner>/common-sense-skills
```

## The skills

| Skill | What it guards |
| --- | --- |
| `absence-claim-verification` | Reporting that something does not exist, is not sold, is unavailable, or is the nearest option — including total claims such as "none" or "all". Proves the search works (sensitivity control) before an empty result is used as evidence. |
| `credential-login-retry-limit` | Credential sign-ins that fail or block. Classifies the first failure, caps attempts (1 when the reason is unclear, 2 after a plain rejection), suppresses silent tool retries, and hands control back before the account locks. |
| `live-price-verification` | Quoting a price as obtainable. Requires a live product page for the exact configuration, keeps list and points-effective prices separate, and checks sale prices against other stores and price history. |
| `email-count-verification` | Stating or acting on email counts. Requires enumerating the actual set, checks a bulk action against the enumerated count and identity, and shows the set (senders, sample subjects, protected mail) before acting. |
| `external-ai-handoff-verification` | Work handed to an external AI or service. Reserves deliverables at named destinations in advance and accepts work only after the deliverable itself — not the completion report — is verified. |
| `generated-image-spec-review` | Declaring a generated image settled. Freezes a fixed specification first, then judges every fixed item against the actual image and its registered canonical file. A generator's self-check is treated as a claim, not evidence. |
| `restate-and-provisional-go` | **Season 2.** Starting work on a loose request. Restates the request in the agent's own words — understanding, what it will do, and what it will NOT do — and takes the user's provisional go before starting. A provisional go never substitutes for final approval at a committing step. Not for small, single-step tasks. |
| `preregister-comparison-criteria` | **Season 2.** Comparison research whose conclusion can be moved by how the data is cut. Fixes the period and criteria before results are inspected, requires drift to be announced on the spot, and keeps post-hoc comparisons labeled as post hoc. Numbers come only from actual results. |
| `periodic-memory-inspection` | **Season 2.** An agent's long-term memory store, inspected on a fixed cadence: size and growth measured, expired entries, pointer-demotion candidates, and rules that may have become shackles listed. The inspection only measures and reports; cleanup happens only after the human decides. |
| `verification-before-completion` | **Season 2.** Any completion claim. No claim of complete, successful, or settled without fresh verification evidence gathered in this turn, run through a five-step gate. Unverifiable claims are reported as unverifiable, never passed over in silence. |
| `consistency-check` | **Season 2.** A long document that may disagree with itself. Finds contradictions, possible discrepancies, and notation drift, quoting both sides. The checker finds; the writer decides; nothing is fixed silently. Runs only when explicitly asked. |
| `changeability-verification` | **Season 2.** Proposing or attempting a change — a delivery time, reservation, setting, contract term, or schedule. Verifies a route to make the change exists first, distinguishes changeable / not changeable / unverified, and attaches no change proposal to what cannot be changed. |

## How the set is meant to combine

- Before any of it: `restate-and-provisional-go` when the request itself is loose, long, or delegated, so the work starts from a checked interpretation.
- Before the analysis: `preregister-comparison-criteria` before any comparison whose framing could steer the conclusion, so the frame is fixed while the answer is still unknown.
- During the work: `verification-before-completion` before any completion claim, and `changeability-verification` before proposing any change.
- Documents: `consistency-check` when the writer asks for a contradiction pass over a long document.
- Maintenance: `periodic-memory-inspection` on a fixed cadence keeps the memory the other skills rely on trustworthy.
- Research and shopping: `absence-claim-verification` for negative findings, `live-price-verification` before any price is quoted, `credential-login-retry-limit` when a store or service needs a sign-in.
- Mail work: `email-count-verification` before any count is stated or any bulk action runs.
- Delegated work: `external-ai-handoff-verification` for anything another AI or service produces; `generated-image-spec-review` for image deliverables within it.

## Verification history

The set was hardened through independent review rounds (two external AI reviewers), a 12-scenario behavioral test on a separate model (11/12 at first run; the failing and flagged scenarios were fixed and re-tested to pass), comparison against published skills in the same genres, and a final full-set review that closed with no required changes. Season 2's first skill went through the same pipeline — independent GPT review, a re-check that closed all-green, and a Claude final check with no required changes. Season 2's second skill went through four GPT rounds (closing at 11/11 scenario checks) and a Claude final check with no required changes. Season 2's remaining four skills went through the same pipeline as one batch — GPT review and re-check, a Claude final check (one required fix, closed), and a final GPT diff confirmation — ending with all six season-2 skills adopted and no remaining changes.
