---
name: email-count-verification
description: Verify mail counts against the enumerated set before stating or acting on them. Use whenever you state, summarize, or report how many messages or conversations match a scope, and before and after any bulk action on a set of messages.
license: MIT
---

# Email count verification

## Count the enumerated set

- Count only the messages you actually retrieved through the mail tools available in your environment, for the stated scope and date range.
- Never quote a search result estimate or a partial page total as the exact count for a sender or a topic.
- Page through the full result set when a count will be stated or acted on.
- Count unique identifiers for the requested unit, and deduplicate overlapping pages, searches, and repeated retrievals.
- Treat enumeration as complete only when the available evidence confirms that no further matching results remain. Do not treat retrieval limits, truncation, or errors as completion.
- Keep the retrieved identifiers until the count is reported and, when a bulk action is planned, until the action and its verification are complete.
- Record the exact query, filters, and scope used to enumerate the set, so the count can be repeated or audited against the same set.
- Count conversations when the task calls for conversation counts, and count messages when the request is about messages. Name which unit you counted.
- If the task does not specify a unit, default to counting messages, and say so when you report the count.
- If the requested unit is ambiguous, clarify it or state the interpretation used for a read-only count. Resolve the ambiguity before any bulk action.
- Do not substitute conversation counts for message counts or count all messages in a conversation when only some match the requested scope.
- If the available mail tools cannot enumerate the requested unit, report that count as unverified rather than estimating it from another unit.

## State a count only after verification

- State a count only after the enumerated count is complete for the stated scope.
- Give the count with its scope, such as the sender, the mailbox, and the date range, and state the verification time and relevant time zone, so the user can check it against the same set. If the verification time cannot be determined, say it is unknown rather than estimating it.
- When enumeration is incomplete, say how many you verified and that the total is still uncounted, and do not give a rounded total as if it were exact.
- When a later check changes a count, report the new verified count and explain whether the earlier count was incorrect or the underlying set or scope has changed. Correct an erroneous earlier count explicitly.

## Show the set before a bulk action

- Before you trash, archive, label, move, or delete a set of messages in bulk, show what the enumerated set contains: the count, the main senders — those that account for most of the set — with a sample subject for each, and whether any protected mail is inside it — billing, receipts, orders, shipping notices, account or security mail, or anything doubtful.
- When the enumerated set is large, do not ask for one decision on the undifferentiated total. Present it grouped by sender in small batches, collect the user's decision for each batch, and act on the decided batches. State the grouping and the batch size you used.
- Base a claim that no protected mail is in the set on checking the senders and subjects across the whole enumerated set, and state the scope you checked.
- In a non-interactive or scheduled run, do not perform a bulk action on a set the user has not reviewed. Record the enumerated set's summary — the count, the main senders, and the protected-mail check — as pending user review, and stop.
- If protected mail is inside the set, exclude it from the action or stop and ask, following the user's standing instructions for that category. Do not let a category or query boundary alone decide that everything inside the set is safe to act on.

## Check a bulk action against the count

- Before you trash, archive, label, move, or otherwise change the state of a set of messages in bulk, compare the enumerated count with the count the user named or the count you stated earlier, where such a count exists.
- Verify that the operation targets the same authorized scope and identifiers as the verified set. Matching counts alone do not establish that the sets are identical.
- If the target membership or scope has changed, stop, report the change, and obtain confirmation before acting on the changed set.
- Do not silently expand a message-level action to an entire conversation or allow a dynamic query to include unverified messages.
- When the enumerated count differs materially from the named count, stop and report both counts with their scopes, and wait for the user to confirm the set before acting.
- Treat any difference from an exact count previously stated or approved as material. Treat any violation of a user-specified limit or tolerance as material.
- Treat an approximate count as a lead, not as authorization to act on an arbitrary number of messages. If the intended scope or authorization is unclear, stop and obtain confirmation of the enumerated set before acting.
- After a bulk action, verify the outcome using reliable per-item operation results or a post-action readback of the affected state.
- Report the number confirmed successfully changed, the operation performed, and its scope.
- Distinguish successful, failed, skipped, and unverified outcomes. Identify any messages that remained unchanged or whose final state could not be confirmed.
- Never report the number submitted for processing as the number successfully changed unless the outcome has been verified.

## When enumeration cannot complete

- When a set is too large to enumerate in one pass, report the verified partial count with its date range and treat the remainder as uncounted rather than estimating a total.
- Do not perform a bulk action on an incompletely enumerated set.
- Act on a verified subset only when the user explicitly authorizes that subset and its exact scope and identifiers can be established.
- If the available tools cannot enumerate or safely target the required set, report the limitation and do not claim that the full operation can be completed.
- When the user gives an approximate count, treat it as a lead to verify against the enumerated set rather than as the count to act on.
