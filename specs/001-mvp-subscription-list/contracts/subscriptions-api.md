# Subscription API Contract

The MVP contract is limited to adding a subscription and retrieving the current in-memory list.

## Add Subscription

**Intent**: Add one user-entered URL to the current session.

**Request fields**:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| Url | Text | Yes | Non-empty subscription URL text |

**Successful outcome**:
- The subscription is appended to the current in-memory collection.
- Existing subscriptions are preserved.
- The UI is able to refresh the list immediately.

**Failure outcome**:
- Empty or whitespace-only input is rejected.
- The existing list is unchanged.
- The response communicates that a URL value is required without exposing internal details.

## List Subscriptions

**Intent**: Retrieve all subscriptions in the current session.

**Success outcome**:
- The response contains the current ordered collection.
- An empty collection represents the initial state or a restarted backend.

**No-content behavior**:
- The UI displays an explicit empty-state message rather than a fabricated subscription.

## Excluded Operations

The MVP contract MUST NOT include:
- Feed fetching or parsing
- Feed item retrieval
- Subscription removal
- Subscription persistence
- Sorting or filtering
- Background refresh
- User authentication
