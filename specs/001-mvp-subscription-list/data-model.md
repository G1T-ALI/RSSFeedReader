# Data Model: MVP Subscription List

## Subscription

| Field | Type | Required | Validation | Description |
|-------|------|----------|------------|-------------|
| Url | Text | Yes | Non-empty; no MVP format validation | URL entered by the user |

**Rules**:
- An empty or whitespace-only value MUST be rejected without changing the list.
- No feed reachability or RSS/Atom syntax validation occurs in the MVP.
- Duplicate URLs are permitted unless duplicate handling becomes a later requirement.
- Subscriptions are displayed as entered text in safe UI rendering.

## Subscription List

The subscription list is an ordered in-memory collection of `Subscription` entities for the
running backend process.

**Rules**:
- Initially empty.
- Add appends a valid MVP entry and preserves existing entries.
- List returns the current collection.
- Restart resets the collection to empty.
- Removal, sorting, filtering, persistence, and de-duplication are out of scope.

## State Transitions

| State | Trigger | Result |
|-------|---------|--------|
| Empty | Application starts | Empty list |
| Empty | Add non-empty URL | List contains one subscription |
| Populated | Add non-empty URL | Existing subscriptions remain; new entry is appended |
| Populated | Empty submission | List remains unchanged |
| Populated | Application restarts | List becomes empty |
