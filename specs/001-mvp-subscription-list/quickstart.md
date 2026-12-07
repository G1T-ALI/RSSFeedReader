# Quickstart Validation

This guide validates the MVP without adding implementation code or infrastructure.

## Prerequisites

- A current .NET SDK that supports the selected ASP.NET Core and Blazor WebAssembly projects.
- Backend and frontend projects available at the implementation-plan paths.
- Backend and frontend local ports configured consistently.

## Start the Application

1. Start the backend project.
2. Confirm it listens on the configured local backend URL.
3. Start the Blazor frontend project.
4. Open the frontend URL in a browser.
5. Confirm the backend CORS policy allows the frontend origin.

## Validate Add and List

1. Open the subscriptions page with an empty list.
2. Confirm the UI shows an empty-state message.
3. Enter a non-empty URL and submit it.
4. Confirm the URL appears immediately in the list.
5. Enter a second distinct URL and submit it.
6. Confirm both URLs remain visible and the second is also present.
7. Submit an empty value.
8. Confirm the list does not change.
9. Stop and restart the application.
10. Confirm the list is empty again.

## Validation Expectations

- No feed is fetched or parsed during these steps.
- No subscription item content is expected.
- The UI presents a clear empty state and does not display invented subscriptions.

## Related Artifacts

- User and acceptance behavior: [spec.md](./spec.md)
- Entity and state rules: [data-model.md](./data-model.md)
- API behavior: [contracts/subscriptions-api.md](./contracts/subscriptions-api.md)
