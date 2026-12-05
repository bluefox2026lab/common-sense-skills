# Common-Sense Skills

Skills for AI agents, in three seasons. Season 1 is six verification-first skills. Their shared backbone: **check the actual thing before you assert it or act on it** — an empty search is not proof of absence, a stated count is not the enumerated set, a listed price is not a buyable price, a completion report is not a deliverable. Season 2 adds the disciplines around the work: agreeing on what was asked, fixing the frame before the analysis, keeping long-term memory clean, verifying before claiming done, checking a document against itself, and confirming a change is possible before proposing it. Season 3 turns to the cost of the interaction itself: keeping outgoing drafts structurally unsendable until the send decision, asking decision questions one at a time, reporting handoffs without losing their nuance, leaving single-function jobs to the services built for them, and letting dormant work stay dormant.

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
| `safe-draft-addressing` | **Season 3.** Drafts of outgoing messages kept in a mailbox an agent can send from. The recipient goes at the top of the body and the To/Cc fields stay empty until the send decision; drafts the system cannot protect that way leave the sending workflow as plain text, with a warning against pasting them back. |
| `one-at-a-time-confirmation` | **Season 3.** Decision questions for the human. Overview first, then one question per exchange, each with a recommendation and its reason, the remaining count shown, never more than five items at once — and only for decisions that are genuinely the human's. |
| `handoff-reply-format` | **Season 3.** Replies to handoffs, other agents' messages, and record reports. A headline naming the matter, then about three bullets: the fact and its verification state, what has NOT been done, and the current state with what would resurface the matter — preserving the order and attitude of the original decision. |
| `use-the-dedicated-service` | **Season 3.** Single-function jobs a dedicated service already covers. Leave the job to that service instead of rebuilding it inside the agent; if the service is unavailable, report the limitation and point the user to it rather than silently substituting a self-built result. |
| `stale-item-triage` | **Season 3.** Long-dormant tracked items in periodic reviews. Dormancy is a state, not a defect: report dormant items plainly, and revive an item for a decision only when it is high-priority or carries a deadline. |

## How the set is meant to combine

- Before any of it: `restate-and-provisional-go` when the request itself is loose, long, or delegated, so the work starts from a checked interpretation.
- Before the analysis: `preregister-comparison-criteria` before any comparison whose framing could steer the conclusion, so the frame is fixed while the answer is still unknown.
- During the work: `verification-before-completion` before any completion claim, and `changeability-verification` before proposing any change.
- Documents: `consistency-check` when the writer asks for a contradiction pass over a long document.
- Maintenance: `periodic-memory-inspection` on a fixed cadence keeps the memory the other skills rely on trustworthy; `stale-item-triage` keeps the review itself from crying wolf over dormant items.
- Interaction: `one-at-a-time-confirmation` for decisions that are the human's, `handoff-reply-format` for reporting across chats and agents, `safe-draft-addressing` for drafts an agent leaves in a sendable mailbox, and `use-the-dedicated-service` before rebuilding a tool that already exists.
- Research and shopping: `absence-claim-verification` for negative findings, `live-price-verification` before any price is quoted, `credential-login-retry-limit` when a store or service needs a sign-in.
- Mail work: `email-count-verification` before any count is stated or any bulk action runs.
- Delegated work: `external-ai-handoff-verification` for anything another AI or service produces; `generated-image-spec-review` for image deliverables within it.

## Operating notes

- **Proportional, not all-on.** The set is a set of gates, not a blanket procedure. Apply each skill at the weight of what being wrong would cost: a price quote, a count, a send, or a deletion earns the full check; a small claim earns the lighter move several skills already allow — say it is unverified rather than verifying it to the ground. Casual conversation, quick creative drafting, and trivial single-step questions are outside the set's purpose.
- **Each skill carries its own trigger and exemptions.** The description at the top of each `SKILL.md` states when it fires and when it does not (the restate gate is not for small, single-step tasks; the consistency check runs only when explicitly asked; one-at-a-time confirmation is only for decisions that are genuinely the human's). Read the description as the activation condition, not as advertising copy.
- **When several gates fire on one task,** the hard stops win: the login retry limit and the draft-addressing rule are never traded away for speed. The restate gate is passed once, at the start of the work — it is not a per-step toll.
- **Instruction-only, so adherence varies.** These skills are text, with no scripts and no enforcement layer; how tightly a model holds them varies with the model and with context length, and set forms (such as the handoff reply's roughly three bullets) can drift on smaller models. Treat each form as the target shape and re-anchor by re-reading the skill when it matters. Where a hard safety property is at stake — sending, deleting, charging — pair the instruction-level guard with a system- or tool-level constraint whenever one is available.

## Verification history

The set was hardened through independent review rounds (two external AI reviewers), a 12-scenario behavioral test on a separate model (11/12 at first run; the failing and flagged scenarios were fixed and re-tested to pass), comparison against published skills in the same genres, and a final full-set review that closed with no required changes. Season 2's first skill went through the same pipeline — independent GPT review, a re-check that closed all-green, and a Claude final check with no required changes. Season 2's second skill went through four GPT rounds (closing at 11/11 scenario checks) and a Claude final check with no required changes. Season 2's remaining four skills went through the same pipeline as one batch — GPT review and re-check, a Claude final check (one required fix, closed), and a final GPT diff confirmation — ending with all six season-2 skills adopted and no remaining changes. Season 3's five skills went through the same pipeline — the first as a single run (three GPT rounds, a Claude final check that caught a Bcc exposure and an internal contradiction), the remaining four as one batch (GPT review, diff confirmation, Claude final check with no required changes, final GPT diff confirmation) — ending with all five adopted and no remaining changes.
