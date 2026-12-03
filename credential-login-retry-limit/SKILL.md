---
name: credential-login-retry-limit
description: Stop a failing sign-in before it locks the account. Use whenever a credential sign-in fails, is blocked, or asks for an extra authentication step, and before any second attempt, so retries stay within a safe limit and control returns to the user in time. Also use before the first credential sign-in, to obtain the credential through the proper route and run the checks that cost no attempt. Also use before starting any credential sign-in in a later or scheduled run, to check whether an earlier stop is still pending.
license: MIT
---

# Credential login retry limit

A rejected sign-in is information, not an invitation to try again. Classify the first failure, stay inside the attempt limit, and hand control back before the account locks.

## Get the credential through the proper route

- Obtain the credential through the saved credential store or the approved sign-in flow for the service. Never ask the user to type a password into the chat.
- If no credential is reachable through the proper route, report that and leave the sign-in pending user action. Guide the user to sign in themselves or to register the credential in the saved store. Never request the secret in conversation.
- Before the first submission, check everything that costs no attempt: that a credential exists in the store, that the account identifier matches the target service, and that no stop condition is on record for that service and account.
- A one-time code the user supplies for the current sign-in step may be entered for that step only. It is not a credential to store or reuse, and it does not change the rule against asking for the password itself. A rejected code counts as an attempt toward the limits below.

## Classify the first failure

- Read the exact failure message after the first rejected login and classify it before trying again. If the message cannot be read, treat the reason as unclear.
- Treat a message about consecutive password mistakes, a locked account, or a required unlock step as a credential failure, and stop.
- Treat an explicit environment-level refusal, a blocked page, or a missing form as an environment block, and stop, because repeating the same credentials cannot clear it and each attempt may still count against the account.
- Do not classify a failure solely by when it occurs. Treat an explicit ordinary credential rejection without a lockout warning or another stop condition as a plain rejection. If the distinction is unclear, treat the failure reason as unclear and stop.
- Treat a request for one extra authentication item the user has approved as a continuation, not a failure, and complete only that item.
- This exception does not override any stop condition. If a stop condition is present, stop immediately even when an additional authentication item has been approved.

## Stop before lockout

- Allow at most one credential submission for the target account when the failure reason is unclear, and at most two when the first failure was a plain rejection with no lockout warning.
- Count the initial submission toward these limits. Do not reset the attempt count by changing credentials, browsers, sessions, or access routes within the same unresolved sign-in incident.
- Change at most one thing between the first and second attempt, such as selecting a different saved account entry the user confirms, and never cycle through saved passwords or similar variants.
- Stop at once when any attempt mentions lockout, consecutive mistakes, a waiting period, or a security hold, even if the attempt limit has not been reached.
- Do not let a tool or library retry silently on your behalf, or fall back to an interactive credential prompt in an unattended run. Each silent retry spends an attempt, and a prompt with no human to answer can repeat the failure. Disable such behavior where you can, and count any retry that does occur toward the limit.
- Leave the account untouched after stopping, and do not start a password reset, an unlock flow, or a support contact unless the user asks for that step.

## Report and hand back

- Report which site stopped, the exact failure wording when readable, how many submissions were made, and whether the account reported itself locked.
- If the failure wording or lock status cannot be determined, report it as unavailable or unknown. Do not guess.
- Redact passwords, authentication codes, session tokens, recovery secrets, and other sensitive authentication data from reports and task logs.
- State plainly what only the user can do next, such as unlocking the account or confirming the correct credential. Do not make another attempt until the required user action is confirmed and the stop condition has been resolved.
- In a non-interactive run, record the stop as pending user action and end the affected sign-in procedure instead of waiting.
- Record the outcome and unresolved stop condition in an available persistent task log or equivalent state record.
- A stop condition is a lockout or consecutive-mistake notice, a required unlock step, a waiting period or security hold, or an environment block. Key the record to the service and account, storing no secret in it. When the user confirms a stop condition has been resolved, update the record to show it cleared before making a new attempt.
- Before attempting another sign-in in a later run or session, check that record. Do not retry while the stop condition remains unresolved.
- If persistent state cannot be recorded or retrieved, do not perform unattended sign-in retries. Require user confirmation before resuming.
- Continue the wider task on services that are not blocked, and mark the stopped service as pending user action rather than failed research.

## Prefer a route that already works

- Prefer an already signed-in session or another existing authorized access route over a fresh credential login on the provider's website, when both reach the same information.
- Ask the user to complete the login themselves on a blocked service, rather than spending further attempts from a blocked environment.
- Handing the login itself back to the user is for a blocked service, a missing credential, or after a stop. When a saved credential is available and the user has asked you to sign in, make the attempt under the limits above instead of returning the attempt itself to the user.
- If the environment supports secure session handover, resume using the authorized signed-in session. Otherwise, leave the service pending user action until an authorized access route becomes available.
