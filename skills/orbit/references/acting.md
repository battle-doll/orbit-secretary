# Finite coordination

Use [delegation.md](delegation.md) to select a route and [mandate.md](mandate.md) to bind the assignment. Keep the quick handoff as the default for a request to send instructions. Choose result verification when the user asks to wait for a result, validate it or deliver a finished outcome.

## Before sending

1. Match the exact host, project, task and current user direction. Check the latest activity, decision owner, permitted actions, exclusions, resource limits and expiry. Preserve existing approvals. Resolve duplicate names before dispatch. Exclude the manager and other supervisors.
2. Check whether the worker can produce the required evidence and whether the manager can read it. If a required capability is missing, try another permitted route before sending. Explain any remaining gap. Do not silently replace a requested verified outcome with a handoff.
3. Keep a compact record in the conversation or authorized manager workspace. Include a unique decision ID, target, direction revision, objective, boundaries, deliverables, acceptance checks, expiry and response expected. Give a worker only the context needed for its part. Request the ID with its response. Use independent parallel work only for disjoint assignments. Serialize writes to a shared target.
4. Immediately before each send, recheck the latest instructions, worker state, remaining limits and time. If the target awaits a user decision, only organize requested evidence. Stop on conflicting ownership or changed scope. Send once and retain the actual receipt.

## Reconcile the response

Match the target and decision ID to the current direction. Ignore stale or unrelated replies. A timeout or unclear receipt leaves delivery unknown. Look for authoritative evidence of the original attempt before any further action. Never resend on uncertainty or implement the same assignment concurrently.

- **Sent** means the transport confirmed submission. **Accepted** requires a correlated acknowledgment. **Running** requires evidence of work underway.
- **Declined**, **failed**, **cancelled** and **needs user** each end the current attempt. Preserve the reason and partial results. A worker cannot grant approval. Complete independent in-scope items and return any decision only the user can make.
- **Reported complete** requires checking the evidence. A matching result, correct revision and successful acceptance checks establish **verified completion**. Explain failures and missing checks individually.

## Quick handoff

Report the target title and confirmed state promptly. Optionally take one nonblocking snapshot if supported. Check the schema for a zero-timeout option. Skip blocking-only tools. End the response without waiting for a future acknowledgment or promising a notification.

## Result verification

Follow the specific assignment in this conversation until verified, blocked, stopped or out of time or budget. Prefer a completion event or a bounded host wait over repeated status calls. Use only the remaining approved time. Recheck the clock, scope, stop signals and budget after each return and before any new action. Never reset the deadline on a timeout or reconnect. If delivery is uncertain, use read-only reconciliation. When no authorized progress is possible, report exactly what is missing.

Read the requested artifact, test result or other primary evidence against each criterion. Check failures and contradictions even when the worker says “done”. For a recoverable problem, try a different permitted check. Additional instructions require remaining authorization and a fresh decision ID. At expiry or stop, use already collected evidence only. Send no closure message to the worker and leave the user's original work alone.

## Examples

- “Tell Build to run the tests once.” A queue receipt supports “Sent to Build. Acceptance is unconfirmed.” Return promptly.
- “Have Build run tests and verify the release commit within five minutes.” A green run for an earlier commit proves nothing about this release. Check the correct revision within the original window. Report any missing jobs.
- “Has Build finished?” Read existing evidence only. A worker requesting permission to publish leaves publication pending.
