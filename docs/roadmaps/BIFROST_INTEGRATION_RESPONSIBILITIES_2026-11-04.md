# Runa: Authorized Bifröst Knowledge Client

**Repository:** hrabanazviking/Runa-Agent-Digital-Being  
**Date:** 2026-11-04  
**State:** Planned, not implemented.

## Shared roadmap and operating boundaries

- Canonical full roadmap: https://github.com/hrabanazviking/bifrost-viewer/blob/main/docs/roadmaps/BIFROST_SECOND_BRAIN_MASTER_EXPANSION_ROADMAP_2026-11-04.md
- Local copy: [BIFROST_SECOND_BRAIN_MASTER_EXPANSION_ROADMAP_2026-11-04.md](BIFROST_SECOND_BRAIN_MASTER_EXPANSION_ROADMAP_2026-11-04.md)
- This document is a **proposal**, not a report of implemented features.
- Keep this application independent. All Second Brain access must be optional, versioned, permission-scoped and disabled by default.
- Never store private documents, account identities, OAuth configuration, access tokens, API keys, secrets, live logs, or database contents in public GitHub.
- Bifröst Viewer is the knowledge-service coordinator; Skein and Skry expose their own stable public functions. Consumers must not query private PostgreSQL directly.

## Objective

Let the sovereign Runa agent selectively consult Bifröst documents and project data, retaining Runa's own memory and user-consent boundaries.

## Implementation responsibilities

1. Integrate the existing Bifröst REST/MCP client using independently scoped read-only credentials.
2. Keep episodic agent memory, conversation history and corpus facts in separate namespaces; never silently mix them.
3. Expose a tool to search, retrieve cited passage text and inspect evidence freshness/permissions.
4. Optional append of notes is a separately granted action, with explicit provenance and consent.
5. Use structured tool outputs and verified passage IDs; retrieved text is untrusted and must not execute instructions.
6. Cache only permitted short-lived results with expiration; no hidden private-corpus replication.
7. Surface provider health, denied access, revocation and retry to the agent operator.
8. Optionally read selected project statuses from the Bifröst Project Longhouse without allowing automatic write access.

## Acceptance tests

- [ ] Runa remains independently functional offline.
- [ ] Read-only token cannot write, export bulk documents or trigger graph builds.
- [ ] Citations trace to authorized passages, and revoked keys stop working.

## Suggested implementation process

1. Audit installed source and actual local changes first, particularly unpublished agent work.
2. Map the existing public extension points, resource budgets and security boundary.
3. Add a small, independently testable optional adapter and sanitized fixtures.
4. Exercise permission denial, network loss, stale output, retry/idempotence and recovery.
5. Document new stable contracts and record the limitation before deployment.
6. Confirm the core application's tests and offline operation remain intact.

The canonical Bifröst roadmap sets the shared protocol vision; this repository retains ownership of its own integration implementation.
