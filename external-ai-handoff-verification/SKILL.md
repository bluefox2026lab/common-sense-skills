---
name: external-ai-handoff-verification
description: Verify the deliverable, not the completion report. Use when handing work to an external AI, tool, or service, when writing the handoff or instruction for it, when a completion report arrives, before relying on, forwarding, or building on delivered work, and before a follow-up or recurring handoff, to confirm it starts from the last accepted revision.
license: MIT
---

# External AI handoff verification

A completion report is a claim, not evidence. Write every handoff so its delivery can be checked, then accept work only after the deliverable itself, at its named destination, matches what was asked for.

## Write the handoff so delivery is checkable

- Name the exact input files by their canonical location and revision before asking for work, and state what must not change.
- Reserve each output in advance with an exact file name and the exact destination it must be saved to.
- Before handing off the work, establish that the external worker can access the required inputs and deliver the reserved outputs through an available and authorized transfer route, and that you can retrieve and verify them.
- Acceptable evidence is the user's confirmation, a documented capability of the tool, a prior successful transfer, or a small test transfer. An assumption does not count.
- If the required access or delivery route cannot be established, report the limitation and obtain an agreed alternative before proceeding. Do not assume permissions or change sharing settings without authorization.
- Put the delivery step inside the instruction itself, and require the completion report to name each delivered file with its destination and link or ID.
- Keep the exchange compact by passing the request ID (assign one if the task does not already carry one), the canonical source location, the change requested, and the reserved outputs rather than reposting full text.
- State plainly that work left inside the external tool, in a chat reply, or in a local downloads folder does not count as delivered.

## Verify the deliverable, not the report

- Treat a completion claim from the external AI as unverified until you open the named destination and find the reserved files there.
- Verify that each file belongs to the current request and the claimed revision, rather than merely matching the reserved name and destination.
- Use available evidence such as a file ID, revision identifier, modification time, content comparison, or checksum. Do not treat a matching filename or a recent timestamp alone as proof of the requested revision.
- If the intended revision cannot be established, report it as unverified and do not accept it or use it as the basis for dependent work.
- Distinguish delivery from verification and acceptance. A file confirmed absent from its reserved destination is undelivered; an inaccessible destination means delivery is unverified, not proven absent.
- A file present at its reserved destination is only present until it is shown to belong to this request; after that it counts as delivered, but not yet verified or accepted.
- Before the handoff, record the ID and revision of any existing file that already carries a reserved name, so a new delivery can be told apart from an old one.
- If the deliverable cannot be opened or the destination cannot be reached, report the affected work as unverified and stop its acceptance and dependent use. Do not accept it, forward it as verified, or build on it based on the report alone.
- Report the blocker and what must be resolved before verification can resume.
- Read the actual deliverable and check it against the source material, including numbers, names, and any item the report claims was fixed or included.
- Break the completion report into individually checkable claims, and compare each claim with the actual deliverable and relevant source material.
- Label each claim as confirmed when supported by evidence, not found when an adequate inspection finds the claimed item absent, contradicted when the evidence conflicts with the claim, or unverifiable when access or evidence is insufficient.
- Judge a not found verdict by an absence-verification standard: check the places such an item would be kept at the destination, and state the scope checked, rather than treating a single look as proof of absence.
- Record the supporting file and evidence location for each verdict where available, such as a page, section, line, or item identifier.
- List anything claimed but not found as missing rather than done. Do not treat an unverifiable claim as confirmed or as proven false.
- Report not found and contradicted claims as failed items, and unverifiable claims as unverified items.
- Check a sample of specific items by name when the deliverable is long, and widen the check when the sample disagrees with the source.
- State the scope and limits of any sampling. Do not label unsampled claims or items as individually confirmed.
- Verify all mandatory correction items and acceptance-critical requirements before declaring them complete.
- If the required verification cannot be completed, report the verified subset and the remaining unverified items rather than claiming full completion.
- Report the verdict with the files you actually opened, the items confirmed, the items that failed, the items still awaiting a later stage such as layout or production, the unverified items, and the verification date and time with its relevant time zone.
- If the verification time or time zone cannot be determined, report it as unknown rather than estimating it.

## Close the loop

- Send corrections back as a numbered list tied to the source passage or file, so the next round can be checked item by item.
- Reopen the revised deliverable at its destination and identify the revision and actual change scope.
- Recheck the corrected items and anything they affect, and verify that protected or unchanged material has not been altered outside the authorized scope.
- Use a revision comparison or other available evidence where possible. If unexpected changes are found or the impact cannot be bounded, widen the verification instead of relying on the previous verdict.
- Report any change outside the authorized scope as a failed item and send it back as a correction. Do not accept the revision until it is resolved.
- Once accepted, record the final accepted revision beside the request ID, including the canonical deliverable location, available revision evidence, and the acceptance verdict.
- Mark a revision as accepted only after the required verification has passed and any required user or designated reviewer approval has been obtained. Do not substitute a verification verdict for an approval that is outside your authority.
- If it is unclear whether approval is required, ask the user.
- Before a follow-up or recurring handoff, retrieve the acceptance record and verify that the intended input is the last accepted revision.
- If the accepted revision or required approval cannot be established, stop the dependent handoff and request clarification rather than using an earlier draft or an unaccepted revision.
- If no persistent record is available, report that limitation and require the accepted input to be identified before a later or unattended handoff.

## Alternatives for better results

- Prefer a direct read of the manuscript or source file over a rendered copy when the check turns on exact wording or numbers.
- Split a large job into a proofing round and a production round, each with its own reserved outputs, when one round would mix judgment calls with mechanical output.
- Ask the external AI to flag items it cannot decide as needing confirmation instead of letting it settle them silently.
