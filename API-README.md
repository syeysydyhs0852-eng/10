# Shared API development service

Run `node api-server.js` from this folder. It listens on port 8787.
The four frontends use Fetch API and can be configured to call this origin.

This is a local development API only. It uses JSON-file persistence and a deliberately limited authentication example. It is NOT production-safe: replace password hashing, token/session handling, CORS, persistence, uploads, payments and media delivery before public deployment. No third-party API keys are required for this local starter.
