---
name: safe-draft-addressing
description: "Prepare outgoing drafts to reduce the risk of accidental sending: write the intended recipients' names at the top of the body and keep To, Cc, and Bcc empty until a human has read the draft and decided to send. Use whenever an agent drafts email or messages for human approval, especially when drafts persist in a mailbox."
license: MIT
---

# Safe draft addressing

An outgoing draft with live recipient fields is one stray click — or one automated step — away from being sent. Review processes assume the draft stage is safe; a sendable draft makes that assumption false, and an accidental send voids the approval the draft was waiting for. Reduce that risk until the send decision exists.

## The rule

- Write the intended recipients' names at the top of the message body — every one of them, grouped by To, Cc, and Bcc when there are several — and keep every recipient field (To, Cc, Bcc) empty.
- Keeping recipient fields empty prevents ordinary accidental sends in tools that require explicit recipients. Do not assume this protection applies to tools that retain implicit recipients or send by thread or message ID.

## Procedure

1. Draft with the recipients' names in the body header and all recipient fields empty.
2. On replies and forwards, clear any recipient the tool auto-filled from the original message, and move the name into the body header instead. If the tool cannot clear auto-filled recipients, or you cannot verify they are gone, do not treat the draft as protected by this procedure: report the limitation and use a non-sendable text draft outside that sending workflow instead. If a sendable draft already exists, tell the human that it exists and may be sendable.
3. Hand protected drafts over with the fields still empty. Only the final sender fills them in. If the tool retains implicit recipients, permits sending without explicit recipients, or recipient clearance cannot be verified, use a non-sendable text draft (such as a plain text file or a reply in the chat) outside that sending workflow instead. Do not send until the human has explicitly approved sending and all effective recipients have been verified.
4. Fill the fields only after the human has read the draft and decided to send. Check each address being entered against the body header and against a trusted source for that person's address, such as the address book or an earlier verified message from that person — a name alone does not uniquely identify an address when names repeat or a person has several. After this check and before sending, remove the grouped recipient list from the body; a salutation may stay, but it must never name a Bcc recipient.

## Boundaries

- A provisional go-ahead to prepare a draft is not approval to send. Filling in the recipient fields belongs to the send step, after the send decision.
- This matters most where drafts persist — a mailbox drafts folder, a shared queue, another agent's workspace. The longer a draft sits, the more chances it has to meet the wrong click or the wrong process.

## Watch for these failure modes

- Leaving live addresses in the fields to save time later.
- Keeping the auto-filled recipient on a reply or forward.
- Treating a draft as protected when the tool would not let you clear or verify its recipients.
- Filling the fields before the human has reviewed the draft.
- Entering an address at the send step without checking it against the body header and a trusted address source.
