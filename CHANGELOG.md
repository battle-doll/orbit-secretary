# Changelog

## 0.3.2 - 2026-12-15

Use `battle-doll` as the developer name in every language.

## 0.3.1 — 2026-12-15

- Add five localized briefing checks for Windows, macOS and Linux. Validate the developer alias and support, privacy and terms URLs in both packages.

## 0.3.0 — 2026-12-14

- Keep the quick handoff for send-only requests. When asked to verify the result, check the correct assignment and revision within the original time and budget.
- Distinguish failure, cancellation, refusal and pending user decisions. Keep incomplete work visible when another task succeeds.
- Include English, Korean, Japanese, Simplified Chinese and Russian guides in both archives. Preserve task names and error codes when reporting across languages.
- Block email addresses, session identifiers, private submission IDs and unreviewed PNG metadata during packaging.
- Validate both the fast CI matrix and the full three-platform release matrix.

## 0.2.0

- Briefings lead with progress, meaningful blockers and decisions. Details are available on request; important failures and uncertainty remain visible.
- Manager conversations prefer delegating benchmarks and work estimated at one minute or more. Work estimated at ten minutes or more is handed off within the available authorized routes.
- After dispatch, Orbit gives a short update on the known state and returns without waiting for completion. Missing acknowledgment holds further sends.
- An explicit request to perform a particular job directly takes precedence within the authorized scope. New user-owned tasks still require an explicit request.
- Added a source-only delegation reference evaluator and boundary tests, including safe handling of oversized estimates. These do not install a native enforcement gate, scheduler or cancellation mechanism.
- Updated the English, Korean, Japanese, Simplified Chinese and Russian introductions and usage guidance.
