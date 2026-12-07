# Phase 0 Research: MVP Subscription List

## Decision: Use an in-memory backend collection

**Rationale**: The MVP requires session-only subscription state and excludes persistence,
databases, and removal behavior. A process-owned collection is the smallest implementation that
supports independent add/list API operations and reset-on-restart behavior.

**Alternatives considered**:
- Browser-only state: rejected because the chosen architecture assigns data operations to the
  backend and future phases require an API foundation.
- Database storage: rejected because persistence is explicitly deferred.

## Decision: Expose separate add and list operations

**Rationale**: Separate operations map directly to the two MVP user actions and permit
focused contract, integration, and UI tests.

**Alternatives considered**:
- Mutating state through a single generic endpoint: rejected as less explicit and harder to test.
- Frontend-only mutation: rejected because the approved architecture assigns application data
  operations to the backend.

## Decision: Use configuration for frontend API and backend CORS ports

**Rationale**: The frontend and backend run on separate local ports. Configuration prevents
hard-coded coupling and allows local startup to be verified consistently.

**Alternatives considered**:
- Hard-coded API and CORS origins: rejected because changing local ports would require code edits.
- A reverse proxy: rejected because it adds unnecessary MVP complexity.

## Decision: Defer URL validation and all feed operations

**Rationale**: Stakeholder scope and the feature specification explicitly assume valid URLs and
do not require feed fetching or parsing. Validation and network behavior would add complexity
without changing MVP acceptance outcomes.

**Alternatives considered**:
- HTTP reachability or feed parsing check: rejected because it introduces network dependencies
  and error-handling behavior outside MVP scope.
- Full URL syntax validation: deferred until URL validation is an explicit feature requirement.

## Decision: Use xUnit and the appropriate ASP.NET/Blazor test tools

**Rationale**: This supports focused backend contract/integration tests and UI behavior checks
while keeping test dependencies limited to the MVP.

**Alternatives considered**:
- No automated tests: rejected by the project constitution.
- End-to-end browser automation first: deferred until the basic UI and API contracts are stable.
