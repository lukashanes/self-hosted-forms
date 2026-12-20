# Self-Hosted Forms

[How it works](ARCHITECTURE.md) · [Operations](docs/OPERATIONS.md) · [Threat model](THREAT_MODEL.md) · [Security reports](SECURITY.md) · [Česky](README.cs.md)

Self-Hosted Forms is an open-source form backend for static sites and plain HTML forms. It receives contact form submissions, stores them in **your own database**, filters spam and emails your team. Run it on **Cloudflare Workers** (D1, R2, Turnstile) or on **your own server** with Docker (Node.js, PostgreSQL, SMTP).

Use it when you want a self-hosted alternative to hosted form endpoints such as Formspree, Getform or Netlify Forms and need to keep the data.

- Stores first, emails second. A mail outage does not lose a submission, and a limited emergency copy covers a database outage.
- Duplicate-safe retries, daily limits, file uploads with content checks, optional visitor confirmation and Google Sheets export.
- One instance and one database per site. No telemetry, no central service.
- Czech and English messages. The optional [browser client](client/brana.js) handles submission IDs, drafts and retries without dependencies.

> **Status.** There is no numbered release yet. The server version (Docker, PostgreSQL) and the update tooling are the newest parts and the least tested in real use. Code identifiers are in Czech, see the [glossary](ARCHITECTURE.md#where-things-are-in-the-code).

```text
HTML form → POST /s/{site}/{form} → origin, size and field checks → verification status
    ├─ files → private R2 or disk/S3
    ├─ submission + jobs → D1 or PostgreSQL → team mail, optional confirmation / Sheets
    └─ database outage → limited text backup in file storage → recovery job
```

An accepted request returns HTTP 200 with `potvrzenka` (receipt) and possibly `odmitnuto` (rejected files). Keep the same UUID and content for a retry. Conflicting reuse can return 409. A receipt does not establish mail delivery. Jobs may run more than once or be deferred after failures. The gateway provides no form designer, inbox, visitor identity verification or malware scanning. See [limits and recovery](docs/OPERATIONS.md).

## Try the code

Use Node.js 24 and npm. Run from the repository root.

```sh
npm ci
npm test
npm run typecheck
```

Tests use synthetic data, simulated services and SQLite for D1. PostgreSQL cases require a disposable local `TEST_PG_URL`. Browser tests are separate. See [Contributing](CONTRIBUTING.md).

## Cloudflare Worker

1. Copy [wrangler.example.jsonc](wrangler.example.jsonc) to `wrangler.local.jsonc`. It uses [the single-site entry point](src/beh/vydani.ts) with [example.com](priklad/priklad.json) encoded as a string in `WEB_JSON`. The resource names and ID are examples.
2. Run the following in a local development environment. The second command keeps running. Use another terminal for the health check.

```sh
npx wrangler d1 migrations apply DB_PRIKLAD --local --config wrangler.local.jsonc
npx wrangler dev --local --config wrangler.local.jsonc
curl http://127.0.0.1:8787/zdravi
```

The sample endpoint is `/s/priklad/contact`. The health check only tests liveness. For a hosted instance, provision separate D1 and private R2 storage, apply [the site migrations](migrations-web), configure Email Sending, a verified sender, recipients, HTTPS routing and the maintenance trigger. Set `TS_PRIKLAD` privately for Turnstile. Review the [binding map](docs/OPERATIONS.md) before connecting any visitors.

## Server with Docker Compose

1. Copy [web.example.json](web.example.json) to `web.local.json`. The sample endpoint is `/s/test/kontakt`. This server starts with verification disabled. Submissions are unverified and visitor confirmations are unavailable.
2. In a private environment set distinct `POSTGRES_PASSWORD` and `BRANA_HESLO`, plus `ADMIN_TO`, `SMTP_HOST`, `SMTP_USER`, `SMTP_PASSWORD` and `ZALOHY`. Use an isolated test mail sink supporting implicit TLS and AUTH PLAIN. Provide a private absolute backup directory writable by UID 1000. Use a separate Compose project and volumes per site.
3. Start [Compose](compose.yaml) and check the loopback listener.

```sh
docker compose config --quiet
docker compose up -d --build
curl http://127.0.0.1:8080/zdravi
```

Expect `{"ok":true}`. Put a TLS proxy in front before exposing the service. Serve `brana.js` from your site. Configure `data-brana` with the full endpoint and match the form field names to the JSON. Even synthetic POST requests can queue real mail. Use isolated destinations.

## Your own domain

The backend does not depend on its hostname. Run it on a subdomain of the site it serves, for example `forms.example.com`.

- **Cloudflare Worker.** The domain must be an active zone in the same Cloudflare account, and the hostname must not have a CNAME record yet. Add the route below to your Wrangler file and deploy. Cloudflare creates the DNS record and the certificate.
- **Docker.** Point a DNS record for the subdomain at your TLS proxy and forward it to the loopback listener.

```jsonc
"routes": [{ "pattern": "forms.example.com", "custom_domain": true }]
```

Then set `data-brana` to `https://forms.example.com/s/{site}/{form}`. `hosts` in the site settings lists the websites that send the form, not this hostname. If the website sends a Content-Security-Policy, allow the hostname in `connect-src`. Rate limit `/s/` on this hostname at the edge.

[Apache License 2.0](LICENSE) · [Governance](GOVERNANCE.md) · [Changes](CHANGELOG.md)
