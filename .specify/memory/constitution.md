<!--
Sync Impact Report:
- Version change: N/A -> 1.0.0
- Modified principles: none (initial concrete constitution)
- Added sections: Core Principles; Security and Reliability Constraints;
  Development Workflow and Quality Gates; Governance
- Removed sections: none
- Follow-up TODOs:
  - TODO(RATIFICATION_DATE): Confirm the original project constitution adoption date.
-->

# RSS Feed Reader Constitution

## Core Principles

### I. Security by Design

The project MUST treat every external or user-controlled boundary as untrusted. Feed URLs,
HTTP responses, configuration values, and any future stored or rendered content MUST be
validated and encoded or sanitized before use. Secrets MUST NOT be committed or exposed in
client configuration. The future feed-fetching layer MUST apply timeouts, restrict unsafe
requests where practical, and surface actionable but non-sensitive errors. This is required
because remote feeds are an external-input and network boundary, even for a simple MVP.

### II. Maintainable Architecture

The ASP.NET Core Web API backend and Blazor WebAssembly frontend MUST preserve clear
responsibilities: the API owns application operations and data access, while the UI owns
presentation and user interaction. Components SHOULD be small, cohesive, and replaceable.
Shared models and contracts MUST be explicit, and dependencies MUST be injected rather than
hidden in static application state. This separation keeps the MVP simple while permitting
future persistence, feed fetching, parsing, and background processing.

### III. Testable and Measured Quality

Behavior MUST be verifiable through focused automated tests at the appropriate layer.
Backend subscription operations and contracts MUST have unit or integration coverage, and UI
changes MUST verify the user-visible outcome. Builds and tests MUST be reproducible through
documented commands and MUST pass before merge. Tests SHOULD cover security-sensitive and
failure cases when those behaviors are implemented.

### IV. Code Quality and Reliability

Production code MUST use clear C# naming, consistent formatting, and small functions with
single responsibilities. Compiler warnings SHOULD be treated seriously, and no feature change
MAY rely on swallowed exceptions or hidden fallback behavior. Configuration such as API base
URLs and CORS origins MUST come from established configuration sources and be verified for
local frontend/backend coordination. Reliability improvements MUST preserve the MVP scope and
be justified by a concrete requirement.

### V. Simplicity and Incremental Delivery

Implementation MUST follow the MVP-first scope: subscription add and list behavior first,
using in-memory storage and no feed fetching or parsing unless that phase is explicitly
started. Deferred capabilities, including persistence, removal, polling, rich rendering,
read-state tracking, and discovery, MUST NOT be added speculatively. When a later feature
requires added complexity, the implementation MUST document the required tradeoff and prefer
the smallest design that satisfies the next verified user outcome.

## Security and Reliability Constraints

The project MUST keep sensitive values out of source control and MUST NOT log credentials,
tokens, or private request data. Blazor and API communication MUST use explicit CORS
configuration consistent with the application ports. Future outbound feed requests MUST use
bounded timeouts and MUST handle network and malformed-feed failures without crashing or
disclosing internals. External content rendered in the UI MUST be escaped or sanitized.

The current MVP MUST remain local, in-memory, and cross-platform. It MAY avoid URL validation
and network operations only while they are not required by scope. When URL validation or feed
fetching is introduced, it MUST become a tested behavior rather than an unverified assumption.

## Development Workflow and Quality Gates

Every change MUST begin from a defined scope and MUST remain limited to that scope. The
implementation MUST preserve the one-root-route constraint and remove Blazor template demo
pages before adding MVP UI features. Pull requests MUST verify at least the relevant build,
tests, local startup, and browser or API behavior for the changed area.

Before merge:

- The backend and frontend MUST build and start without routing or configuration errors.
- Subscription add and list behavior MUST work for the MVP or the relevant Extended-MVP scope.
- Security-sensitive changes MUST include abuse or failure cases in review and tests.
- Any intentional complexity or new dependency MUST be documented with a concrete benefit.

## Governance

This constitution supersedes informal implementation preferences for this project. Amendments
require a documented rationale, an updated constitution version, and synchronization of any
directly affected specifications or implementation guidance. The project owner approves
amendments and verifies that existing work is compatible or has a defined migration step.

Compliance reviews MUST occur during pull-request review and before feature completion.
Reviewers MUST check scope adherence, security boundaries, test evidence, maintainability,
and the quality gates in this document. A violation requires correction or an explicitly
approved migration plan before merge.

Version changes follow semantic versioning: MAJOR for incompatible governance or principle
removals/redefinitions, MINOR for a new principle or materially expanded requirement, and
PATCH for clarifications or non-semantic refinements.

**Version**: 1.0.0 | **Ratified**: TODO(RATIFICATION_DATE): Confirm the original adoption date | **Last Amended**: 2026-12-06
