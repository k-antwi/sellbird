# Running Sellbird on Coolify

[Coolify](https://coolify.io) builds and runs Sellbird on your own server from
this repository, behind its proxy with an https address. Use
`docker-compose.coolify.yml`, not `docker-compose.yml`: the plain Compose file
uses host networking and a loopback-only dashboard, which a reverse proxy
can't reach.

## How it differs from the local setup

- **The dashboard answers to one https address.** `SELLBIRD_PUBLIC_URL` (for
  example `https://sellbird.example.com`) is the only name it accepts besides
  loopback. Every API call still needs the dashboard token; the address is
  read once at start, so editing `.env` can't widen it. It must be https:
  the token must never cross the network in clear text.
- **Your files live in a volume.** `SELLBIRD_HOME=/data`: `sellbird.yaml`,
  `sellbird.local.yaml`, `.env`, `prompts/`, `skills/` and `data/` sit in the
  `sellbird-data` volume, seeded with the defaults on first start. The code
  comes from the image, so a redeploy never touches them.
- **Claude's login lives in a second volume** (`sellbird-claude`), so it
  survives redeploys.

## Deploy

1. In Coolify: **New resource → Public/Private repository**, pick this
   repository and branch, choose the **Docker Compose** build pack and set the
   compose file to `/docker-compose.coolify.yml`.
2. On the `sellbird` service, set the domain to your address with the
   container port, e.g. `https://sellbird.example.com:5555` (the `:5555` only
   tells the proxy which container port to use).
3. Under **Environment variables**, set:
   - `SELLBIRD_PUBLIC_URL=https://sellbird.example.com` (same address, no port
     or path). Deploys stop with an error until it is set.
   - Optionally `TZ` (log timestamps), e.g. `Europe/London`. Quiet hours use
     `usage.quiet_hours.timezone` in your config.
   - Optionally `CLAUDE_CODE_OAUTH_TOKEN` (see step 5).
4. Deploy. The first build takes a few minutes (Chromium and the Claude CLI).
5. Sign Claude in, once. Either:
   - open the service's **Terminal** in Coolify, run `claude`, then `/login`,
     and follow the link (stored in the `sellbird-claude` volume; this also
     lets the Usage gauges read your quota), or
   - run `claude setup-token` on your own computer and save the result as
     `CLAUDE_CODE_OAUTH_TOKEN` in Coolify, then redeploy.
6. Open the unlock link. It is printed in the deploy logs
   (`https://sellbird.example.com/#token=…`), or run
   `python -m sellbird dashboard --url` in the Terminal. Keep it private: anyone
   with it can use the dashboard.

## Setting up

Use the Coolify Terminal for anything you would run on a laptop, with
`python -m sellbird` in place of `sellbird`:

```bash
python -m sellbird setup
```

```bash
python -m sellbird train https://your-website.example
```

Keys typed into the dashboard (Set up → Sending and keys) are saved to
`/data/.env`. Keys set as Coolify environment variables win over `.env`, and
change only on redeploy.

**Mail sign-in.** Gmail and Microsoft 365 sign-in finish on a `localhost`
address, which a browser can't reach inside a server. Either sign in on your
own computer (`sellbird gmail auth` or `sellbird microsoft auth`) and copy the
token file from your `data/` folder into the volume's `data/` folder, or use an
SMTP + IMAP mailbox, which needs no sign-in.

## Hardening (optional)

The token is the lock. To add a second one, put Coolify's basic auth or an IP
allowlist on the domain. Back up the `sellbird-data` volume: it holds your
database, keys and training.

## Updating

Redeploy from Coolify. Your volume is kept. If you change the dashboard port,
change it in the compose `command`, `expose`, `SERVICE_FQDN_SELLBIRD_5555` and
the domain, and in the Dockerfile health check.
