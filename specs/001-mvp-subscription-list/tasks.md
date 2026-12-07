# Tasks: MVP Subscription List

**Input**: Design documents from `/specs/001-mvp-subscription-list/`

**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Create the backend and frontend projects and establish the solution structure

- [ ] T001 Create the repository solution and base directories in RSSFeedReader.sln
- [ ] T002 Initialize the ASP.NET Core Web API project in backend/RSSFeedReader.Api/RSSFeedReader.Api.csproj
- [ ] T003 Initialize the Blazor WebAssembly project in frontend/RSSFeedReader.UI/RSSFeedReader.UI.csproj
- [ ] T004 Add both projects to RSSFeedReader.sln
- [ ] T005 Configure Debug and Release build configurations for both projects in RSSFeedReader.sln

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before any user story can be implemented

**CRITICAL**: No user story work can begin until this phase is complete

- [ ] T006 Replace the default backend launch configuration and route setup in backend/RSSFeedReader.Api/Program.cs
- [ ] T007 Configure a process-owned subscription collection and dependency injection in backend/RSSFeedReader.Api/Program.cs
- [ ] T008 [P] Define the shared subscription request and response models in backend/RSSFeedReader.Api/Models/Subscription.cs
- [ ] T009 [P] Add the Blazor subscription API DTO and response types in frontend/RSSFeedReader.UI/Models/Subscription.cs
- [ ] T010 Configure frontend API base URL and backend CORS origin from configuration in frontend/RSSFeedReader.UI/wwwroot/appsettings.json and backend/RSSFeedReader.Api/appsettings.json
- [ ] T011 Register the typed HttpClient in frontend/RSSFeedReader.UI/Program.cs
- [ ] T012 Remove Blazor template demo pages and establish one root subscriptions route in frontend/RSSFeedReader.UI/Pages/Subscriptions.razor and frontend/RSSFeedReader.UI/App.razor

**Checkpoint**: Foundation ready - user story implementation can now begin

---

## Phase 3: User Story 1 - Add a Feed Subscription (Priority: P1) MVP

**Goal**: Allow a local user to enter a feed URL and append it to the session subscription list

**Independent Test**: Start with an empty list, enter a URL, submit it, and verify the URL appears while existing entries remain

### Implementation for User Story 1

- [ ] T013 [US1] Implement subscription add and list operations in backend/RSSFeedReader.Api/Services/SubscriptionService.cs, enforcing the canonical `Subscription.Url` rules from data-model.md
- [ ] T014 [US1] Implement `POST /subscriptions` to append a valid entry according to contracts/subscriptions-api.md in backend/RSSFeedReader.Api/Program.cs
- [ ] T015 [US1] Implement `GET /subscriptions` to return the ordered collection according to contracts/subscriptions-api.md in backend/RSSFeedReader.Api/Program.cs
- [ ] T016 [P] [US1] Add the URL entry form and submit action to frontend/RSSFeedReader.UI/Pages/Subscriptions.razor
- [ ] T017 [US1] Add frontend add-service handling that posts a non-empty `Subscription.Url` and refreshes the list in frontend/RSSFeedReader.UI/Services/SubscriptionApiService.cs
- [ ] T018 [US1] Preserve the existing list after successful adds and handle required-URL validation from the API in frontend/RSSFeedReader.UI/Pages/Subscriptions.razor
- [ ] T019 [US1] Add safe text rendering and immediate post-submit refresh to frontend/RSSFeedReader.UI/Pages/Subscriptions.razor

**Checkpoint**: User Story 1 is independently functional: non-empty submissions append and remain visible

---

## Phase 4: User Story 2 - View Subscription List (Priority: P2)

**Goal**: Display every subscription in the current session and show an explicit empty state

**Independent Test**: Open the page with no subscriptions and verify the empty state; add entries and verify every URL is displayed

### Implementation for User Story 2

- [ ] T020 [P] [US2] Render the ordered `Subscription List` and an explicit empty-state message in frontend/RSSFeedReader.UI/Pages/Subscriptions.razor, as defined in data-model.md
- [ ] T021 [US2] Load the current subscription collection when the page initializes in frontend/RSSFeedReader.UI/Services/SubscriptionApiService.cs
- [ ] T022 [US2] Display duplicate URLs as separate entries when the API returns them, in frontend/RSSFeedReader.UI/Pages/Subscriptions.razor
- [ ] T023 [US2] Ensure successful list requests safely render URL text without feed parsing or item rendering in frontend/RSSFeedReader.UI/Pages/Subscriptions.razor
- [ ] T024 [US2] Verify application restart behavior remains a reset to an empty collection in backend/RSSFeedReader.Api/Services/SubscriptionService.cs

**Checkpoint**: User Stories 1 and 2 work independently and reset behavior is confirmed

---

## Phase 5: Polish and Cross-Cutting Concerns

**Purpose**: Finish documentation and validate the complete MVP flow

- [ ] T025 [P] Update README.md with solution build and local start commands
- [ ] T026 [P] Add local backend and frontend launch instructions to specs/001-mvp-subscription-list/quickstart.md
- [ ] T027 [P] Review CORS and API configuration for safe local frontend/backend coordination in backend/RSSFeedReader.Api/appsettings.json and frontend/RSSFeedReader.UI/wwwroot/appsettings.json
- [ ] T028 Run the quickstart add/list/empty/restart validation in specs/001-mvp-subscription-list/quickstart.md
- [ ] T029 Build and start both projects to verify the MVP works end to end

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - starts immediately
- **Foundational (Phase 2)**: Depends on Setup completion - blocks all user stories
- **User Story 1 (Phase 3)**: Depends on Foundational completion
- **User Story 2 (Phase 4)**: Depends on Foundational completion and can proceed independently of US1
- **Polish (Phase 5)**: Depends on all desired user stories being complete

### User Story Dependencies

- **User Story 1 (P1)**: Independent after Foundational
- **User Story 2 (P2)**: Independent after Foundational, but shares the subscriptions UI with US1

### Within Each User Story

- Backend model and service behavior precede HTTP endpoints
- API implementation precedes frontend API handling
- Core add/list behavior precedes UI integration
- Each story reaches an independent checkpoint before the next priority begins

---

## Parallel Execution Examples

### User Story 1

```text
T013 Backend service implementation
T016 Frontend entry form implementation
T017 Frontend API service implementation
```

Backend service and independent frontend files can proceed in parallel after the shared foundation is complete.

### User Story 2

```text
T020 Empty-state and ordered-list rendering
T021 Frontend API collection loading
T022 Duplicate-entry rendering
T023 Safe URL text rendering
```

These UI tasks touch separate concerns and can be coordinated without changing shared backend behavior.

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational
3. Complete Phase 3: User Story 1
4. Stop and validate add behavior independently
5. Deploy or demo the MVP if ready

### Incremental Delivery

1. Complete Setup and Foundational
2. Add and validate User Story 1
3. Add and validate User Story 2
4. Finish Polish and end-to-end validation

### Parallel Team Strategy

1. Complete Setup and Foundational together
2. Assign backend add/list implementation and frontend UI/API work across team members
3. Verify both user stories against quickstart.md independently

---

## Notes

- [P] tasks affect independent files or concerns
- [US1] and [US2] map tasks to user stories for traceability
- Every constrained field in the data model has an implementing-task citation: `Subscription.Url` is cited in T013 and T017
- Commit after each task or logical group
