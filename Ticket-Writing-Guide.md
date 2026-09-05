

Standards for creating and sizing GitHub issues in this repo.

## Ticket Hierarchy

- **Epic** — a Feature area (e.g. "File Intake / Ingestion"). No acceptance criteria of its own; tracks child issues.
- **Story/Task** — one requirement (e.g. "1.1 Document submission API endpoint"). Independently shippable, independently testable.
- **Sub-task** (optional) — split out only when a story is too large for one PR/reviewer session.

Rule of thumb: if a ticket needs an "AND" in its title, split it.

## Title Format

`<Requirement ID> <Short imperative description>`

Examples:
- `1.1 Document submission API endpoint`
- `1.2 Per-client API credential isolation & auth`

Avoid vague titles like "Fix ingestion" or "API work."

## Required Sections

Every ticket should include:

1. **Requirement** — the original requirement statement, verbatim, plus a link to the parent epic.
2. **Size estimate** — see sizing table below, with a one-line justification.
3. **Acceptance criteria** — a checklist of concrete, testable, binary conditions. Not "handle errors well" but "returns 422 with problem+json body on invalid file type."
4. **Standard practice** — design conventions this ticket should follow (naming, patterns, protocols already used elsewhere in the codebase).
5. **Security checklist** — see standard checklist below; include even if some items are "N/A — no user input" so reviewers know it was considered, not skipped.

## Size and Scope

| Size | Effort | Guidance |
|---|---|---|
| **XS** | < 1 day | Config change, copy fix, single small function |
| **S** | 1–2 days | Single endpoint/component, no new infra, straightforward tests |
| **M** | 3–5 days | New endpoint/service with auth, validation, error handling, and tests; touches 1–2 systems |
| **L** | 1–2 weeks | New subsystem, multiple integration points, migration involved — consider splitting into M-sized sub-tasks instead |
| **XL** | > 2 weeks | Should always be split before work starts; track as an Epic, not a single ticket |

Sizing checklist — bump up a size if any apply:
- [ ] Touches authentication/authorization
- [ ] Introduces a new external integration or dependency
- [ ] Requires a data migration
- [ ] Has async/background processing
- [ ] No existing test coverage in the affected area

## Definition of Ready (before starting work)

- [ ] Acceptance criteria are testable (a reviewer can check pass/fail without asking the author)
- [ ] Dependencies on other tickets are linked
- [ ] Size estimate agreed by the assignee, not just the reporter
- [ ] Security checklist reviewed, not left blank

## Definition of Done

- [ ] All acceptance criteria met
- [ ] Security checklist items addressed or explicitly marked N/A with reason
- [ ] Tests added for new behavior
- [ ] No secrets, credentials, or PII in logs or commit history

## Standard Security Checklist (attach to any ticket touching input, auth, or storage)

- [ ] Input validation on all external input (type, size, format allowlists)
- [ ] AuthN/AuthZ enforced at the data layer, not just the API layer
- [ ] Secrets never logged, never returned after initial issuance
- [ ] TLS enforced; no plaintext transport
- [ ] Rate limiting / abuse protection on public-facing endpoints
- [ ] Audit logging for security-relevant actions (auth attempts, data access, admin actions)
- [ ] Encryption at rest for sensitive/stored data
- [ ] Least privilege: credentials/roles scoped to only what's needed
- [ ] Dependency and library versions checked for known CVEs

## Anti-patterns to Avoid

- **Vague acceptance criteria**: "works correctly," "is secure," "handles edge cases" — replace with specific, checkable conditions.
- **Hidden scope**: a ticket that quietly includes a migration, a new library, or a UI change not mentioned in the title.
- **No size estimate**: every ticket gets sized before it enters a sprint/iteration.
- **Security as an afterthought**: security checklist should be filled in ticket creation, not bolted on during review.
