# JARVIS deployment: Netlify frontend + separate backend

This repository is a LibreChat-based JARVIS application.

## Important architecture note

Netlify serves the built web frontend. It does **not** host the full LibreChat Docker Compose stack. The API server, MongoDB, Meilisearch, RAG API, and vector database must run on a separate server/container host. The browser frontend then connects to that API.

## Netlify site settings

Connect this repository to Netlify and select branch:

`jarvis/netlify-frontend`

The committed `netlify.toml` sets:

- Build command: `npm run frontend:ci`
- Publish directory: `client/dist`
- Node.js: `24.22.1`

Set these environment variables in Netlify after the backend has a public HTTPS URL:

- `DOMAIN_CLIENT`: the public Netlify site URL (for example, the actual `https://...` URL assigned by Netlify)
- `DOMAIN_SERVER`: the public HTTPS URL of the JARVIS API backend

Do not put API keys, database credentials, JWT secrets, or encryption keys in frontend environment variables.

## Backend requirements

Deploy the LibreChat API and its supporting services using the repository's Docker Compose deployment configuration on a container-capable host. Configure the backend's `DOMAIN_CLIENT` to the Netlify site URL and `DOMAIN_SERVER` to the backend URL. Configure secure secrets and a persistent MongoDB volume. Enable HTTPS and restrict CORS/auth origins to the actual frontend domain.

## AI provider and cost control

LibreChat does not include its own AI model. Configure an AI provider on the backend. Do not enable a paid provider or automatic billing without the owner's approval. A local/open model can reduce model charges, but still needs a reachable machine/server to run inference.

## Current deployment status

This commit prepares the frontend build configuration only. It does not claim that the Netlify site or the backend is deployed. A live app requires the Netlify site connection, a running backend, persistent database storage, and a configured AI provider.
