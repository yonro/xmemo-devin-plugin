# Changelog

## [1.0.0-rc.3] - 2026-12-24

- Link the XMemo privacy notice, terms, subprocessors and support from the README.
- State in the policy that health, payment card, bank account and government ID data is never saved.
- Describe the marketplace wrapper folder and the open marketplace pull request; mark older audit records as historical.
- No change to the MCP endpoint, the authorization flow or the four workflows.

## [1.0.0-rc.2] - 2026-10-13

- Declare the supported manifest version/license and validate version parity.
- Keep DCR-compatible URL-only MCP config after Cloud rejected a scopes-only override; document actual requested permissions.
- Move mandatory capability and authorization instructions before generated workflows.
- Add official template validation evidence and itemized Cloud/CLI compatibility audit.

- Adapt pinned Claude checkpoint, handoff and resume workflows reproducibly.
- Add Devin capability, consent, provenance and partial-write safety policy.
- Reject stable releases, version mismatches, source and generated-skill drift.
- Add negative package tests and a real Devin acceptance procedure.

## [1.0.0-rc.1] - 2026-10-12

- Added Devin plugin manifest for the hosted XMemo MCP endpoint.
- Added Recall, Checkpoint, Handoff, and Resume skills.
- Added package, secret, and reference validation with CI.
- Prepared marketplace pinning instructions; no marketplace PR has been submitted.
