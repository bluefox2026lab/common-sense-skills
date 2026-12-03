# Common-Sense Skills

Six verification-first skills for AI agents. The shared backbone: **check the actual thing before you assert it or act on it** — an empty search is not proof of absence, a stated count is not the enumerated set, a listed price is not a buyable price, a completion report is not a deliverable.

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

## How the set is meant to combine

- Research and shopping: `absence-claim-verification` for negative findings, `live-price-verification` before any price is quoted, `credential-login-retry-limit` when a store or service needs a sign-in.
- Mail work: `email-count-verification` before any count is stated or any bulk action runs.
- Delegated work: `external-ai-handoff-verification` for anything another AI or service produces; `generated-image-spec-review` for image deliverables within it.

## Verification history

The set was hardened through independent review rounds (two external AI reviewers), a 12-scenario behavioral test on a separate model (11/12 at first run; the failing and flagged scenarios were fixed and re-tested to pass), comparison against published skills in the same genres, and a final full-set review that closed with no required changes.
