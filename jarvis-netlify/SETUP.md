# JARVIS AI — deployment and service setup

This folder contains the standalone mobile-first JARVIS web app intended for Netlify.

## Included

- Responsive iPhone-first chat interface and installable PWA shell
- Email sign-up/sign-in through Supabase Auth
- Per-account conversations and chat history
- Per-account saved memories with delete controls
- Row Level Security policies for profiles, chats, messages, and memories
- Punjabi, Hindi, and English language guidance
- Browser voice input and read-aloud support where the browser permits it
- Server-side AI function; provider credentials stay on the server, never in browser code
- Offline app-shell caching (AI requests still need an internet connection)

## Supabase database

1. Create a Supabase project.
2. Open SQL Editor and run `supabase/schema.sql`.
3. In Supabase Authentication settings, enable email/password sign-in. For a quick test, email confirmation can be disabled; for a public service, keep email confirmation enabled and configure SMTP.
4. Copy the Project URL and anon/public key. Never use the service-role key in the browser.

## Netlify configuration

Connect the GitHub repository and choose branch `jarvis/netlify-frontend`.

Build settings are in the root `netlify.toml`:
- Publish directory: `jarvis-netlify`
- Functions directory: `jarvis-netlify/netlify/functions`
- No build command is required for the standalone app.

Set these environment variables in Netlify:

- `SUPABASE_URL` — Supabase project URL
- `SUPABASE_ANON_KEY` — Supabase anon/public key
- `AI_API_KEY` — server-only AI provider key (leave unset until the owner approves a provider and spending limit)
- `AI_BASE_URL` — optional OpenAI-compatible API base URL; default is OpenAI
- `AI_MODEL` — optional model name; default is `gpt-4o-mini`
- `JARVIS_ALLOWED_EMAILS` — required comma-separated owner email allowlist; requests are blocked if this is not set
- `DAILY_MESSAGE_LIMIT` — optional per-user daily request limit; defaults to 20 and is capped at 200

Do not expose `AI_API_KEY` in any `VITE_*` or browser variable. Do not commit secrets to GitHub.

## Cost and safety

The application code is open source and has no license charge. Netlify and Supabase may have free tiers with usage limits; verify current limits before production use. AI inference is billed by whichever provider is configured. No provider key is included and no paid AI service is activated by this code. The AI endpoint is closed until an owner email allowlist is configured, and has a default 20-message daily cap. Set provider spend limits before adding a key.

## Current status

The code and deployment configuration are committed in this repository. A live production deployment is **not** claimed until the Netlify site is connected, Supabase is provisioned, the SQL is applied, environment variables are set, and the production sign-in/chat flow is tested. The chat endpoint deliberately returns a clear setup message until an AI provider is configured; it does not fake replies.

## Privacy notes

Supabase Row Level Security is enabled for every user-data table. The server function validates the signed-in Supabase user before forwarding chat requests. The browser receives only the Supabase anon key. Use a strong Supabase project password, enable email confirmation, and review provider data-retention terms before launch.
