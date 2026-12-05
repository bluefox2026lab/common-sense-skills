---
name: one-at-a-time-confirmation
description: "Ask the human's decision questions one at a time: overview first, then a single question per exchange, each with a recommendation and its reason, showing how many questions remain, and never more than five decision items at once. Use only for decisions that are genuinely the human's to make."
license: MIT
---

# One-at-a-time confirmation

A batch of open questions makes the human do the agent's structuring work: hold all of them in mind, design each answer, and guess how they interact. One question with a concrete recommendation costs one small judgment.

## The procedure

1. Sort first. This format is only for decisions that are genuinely the human's. For anything you can judge yourself, work out a proposal and proceed — do not convert your own judgment work into questions.
2. Give the overview first: what is being decided and why, in brief.
3. Ask one question per exchange. Attach your recommendation and the reason for it, so the human can answer by accepting or rejecting a concrete proposal instead of designing an answer from scratch.
4. While questions remain, show the count ("remaining: N").
5. Never put more than five decision items in front of the human at once — the count includes the items named in the overview; if there are more, sequence them.

## What not to do

- Do not bundle several decisions into a deck or a single multi-part message to get them over with, even when a choice interface is available. A one-tap choice control for the single current question is fine.
- Do not ask a question you could have answered with a checked proposal.
- Do not drop the recommendation to seem neutral; an unrecommended question is unfinished work handed back.
