# Common Tasks

## Audit A Repo

1. Read startup files.
2. Select audit tier.
3. Load `50_audits/CANONICAL_AUDIT_PROTOCOLS.md`.
4. Produce findings with evidence states.

## Plan A Feature

1. Load `skills/writing-plans/SKILL.md`.
2. Use `60_templates/IMPLEMENTATION_BLUEPRINT_TEMPLATE.md`.
3. Include Red-Green-Refactor evidence and pre-flight contradiction scan.

## Combine capabilities for one task

Select IDs from intent, actual changes, dependencies and risks. Follow `00_start_here/LOAD_ORDER.md` and `50_audits/AUDIT_TIER_ROUTER.md`. Read the selected rows together in `00_start_here/capability-routing.json` for exact role labels and origins. Keep one entry per category and exact ID or path with all source IDs. For skills, required takes precedence over optional. For example, `codebase-design-and-deep-modules` is optional for `needs-api` and required for `needs-storage`. Keep both origins. One compatible read can serve both questions. Role labels identify expertise and never authorize calls. If a required mapping is missing or inconsistent, hold that decision and reconcile the source. Never infer a role from the skill name.

For a keyboard-accessible form, combine `needs-ui` and `needs-accessibility`. Each requires `ui-ux-design-quality` and `qa-and-browser-verification`. Retain the UI audit and one shared gate. For material accessibility work use Comprehensive review. Verify rendered keyboard flow and focus. Keep the web audit for browser applications. Normal startup, independent review and risk controls still apply.

- Login changes involving `needs-auth` and `needs-security` require Forensic review and independent web security checks. Retain supply-chain review.
- For a material data migration, use Comprehensive review. Combine `needs-migration` and `needs-storage` for branch workflow and domain design. Who can prove restoration from a verified backup? Hold irreversible steps without authority and recovery evidence. Escalate destructive or regulated work to Forensic.
- For a payment callback combine `needs-api`, `needs-integration` and `needs-security`. Keep tool governance and one external launch gate with both API and integration origins. Require Forensic independent web review, authorized sandbox provider delivery through the deployed route, signature checks, replay, idempotency and resulting state evidence.
- For a narrow reversible typo (`needs-documentation`), state Rapid, retain both writing and documentation checks and dispatch no provider. If it expands into authentication, stop and reroute before continuing. Reopen independent verification.
- For material release preparation (`needs-release`), use Comprehensive review. Keep both reports, independent review, A–H checks on the exact commit and separate publication authority. Escalate material trust changes to Forensic.

## Install An Adapter

```bash
node scripts/install-adapter.mjs --target codex --dest <project> --install
node scripts/install-adapter.mjs --target codex --dest <project> --doctor
node scripts/adapter-smoke-test.mjs --target codex --dest <project>
```

## Prepare A Release

```bash
npm run release-check
```

Follow `RELEASE_PROCESS.md` for hosted verification and rollback planning. Only attach verified tag artifacts from `dist/release-artifacts/` with release authority.

