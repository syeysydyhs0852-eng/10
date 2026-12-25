# ZOLLY Movies — implementation note 03

This file documents a distinct implementation concern for this project.

- Keep CSS embedded in HTML documents.
- Keep JavaScript in separate files under `js/`.
- Use the configured Fetch API client for server communication.
- Validate data on the server and enforce role permissions server-side.
- Provide accessible labels, keyboard focus and responsive layouts.
- Display clear loading, empty, success and failure states.
- Do not claim an action succeeded until the server confirms it.
