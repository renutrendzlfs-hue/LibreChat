# JARVIS Phase 1 deployment and integration checklist

This repository is the application source. A GitHub commit does not create a running service; deployment, secrets, and smoke tests are still required.

## Included in this branch

- `librechat.yaml`: JARVIS welcome text, LibreChat user-memory/personalization settings, and keyless Keenable web search + extraction.
- LibreChat already supplies the application UI, account authentication, conversation storage, file upload/chat, and supported provider integrations. Keep those native implementations rather than duplicating them with an insecure custom API.

## Required deployment configuration

Use a private deployment environment or secret manager. Never commit real credentials to Git.

Required values for a production deployment:

- `OPENAI_API_KEY`: an OpenAI API key with API billing enabled. A ChatGPT subscription does not include API usage.
- `CREDS_KEY` and `CREDS_IV`: persistent, unique encryption secrets. Generate strong random values and keep them safe; changing them can make stored encrypted credentials unreadable.
- `JWT_SECRET`: a strong, unique signing secret.
- `DOMAIN_CLIENT` and `DOMAIN_SERVER`: the final HTTPS application URL.
- `MONGO_URI`: a production MongoDB connection string with authentication and network access restricted to the app.
- `ENDPOINTS=openAI`: explicitly enable the OpenAI chat endpoint when using the shared server-side key.
- `ALLOW_REGISTRATION`: decide the account-creation policy before exposing the service. For a private pilot, disable open registration and provision accounts through the supported admin/invite flow.

Also set `ADMIN_PANEL_SESSION_SECRET` if the bundled admin panel is enabled. Use HTTPS, restrict database/network access, and configure backups before storing real user conversations.

## Voice

LibreChat has native speech features, but speech-to-text and text-to-speech availability depends on the selected provider, model, and deployment credentials. Verify microphone capture, transcription, and spoken playback on the deployed HTTPS origin; browser microphone access will not work reliably on an insecure public origin.

## Release and smoke-test gate

Do not announce JARVIS as live until all of these pass on the deployed URL:

1. Sign-up/invitation and login policy behaves as intended.
2. Two separate test accounts cannot read each other's conversations or uploaded files.
3. A real OpenAI API request succeeds using the server-side key.
4. Conversation history persists after logout/login.
5. Memory can be saved, recalled, edited, and deleted by its owner.
6. File upload and document/image questions work.
7. Web search returns attributable sources.
8. Voice input and output work on current iOS Safari and Android Chrome.
9. HTTPS, rate limits, backups, and secret handling are checked.

## Current status

The initial configuration is committed on `jarvis/phase-1-assistant` in a draft pull request. No production host, API key, database, or DNS credentials have been supplied in this repository. Therefore the service is not deployed and these tests have not yet been run.
