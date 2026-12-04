# Configuration Reference

All of these are environment variables — set them in `.env` (Docker or bare Python, both
read it via `python-dotenv`) or as real env vars. See `.env.example`.

| Variable | Default | What it does |
|---|---|---|
| `PORTAL_SECRET_KEY` | *(generated into `instance/secret_key`)* | Flask session key. Optional — a persistent one is generated on first start if unset |
| `PORTAL_PORT` | `5000` | Port the app listens on (under Docker: the port inside the container, published as `HOST_PORT`) |
| `PORTAL_HOST` | `0.0.0.0` | Address the server binds to. `0.0.0.0` = every network interface; set `127.0.0.1` when a reverse proxy or tunnel on the same machine is the only thing that should reach the portal |
| `HOST_PORT` | `5000` | Host port mapped to the container (Docker only) |
| `PORTAL_CHECK_INTERVAL_SECONDS` | `120` | Backend health-check frequency |
| `PORTAL_HEALTH_CHECK_WORKERS` | `6` | How many services are checked at the same time in one health-check cycle. Raise it if you have many services and cycles run longer than `PORTAL_CHECK_INTERVAL_SECONDS` |
| `PORTAL_HEARTBEAT_URL` | *(blank = disabled)* | A URL the portal pings (a plain `GET`) at the end of every health-check cycle — e.g. a healthchecks.io or Uptime Kuma push monitor — so something outside this machine notices when the portal or its host goes quiet. Env-only because such URLs usually carry a secret token |
| `PORTAL_LOG_RETENTION_DAYS` | `7` | How many days of daily-rotated log files to keep. Also how far back **Logs** in the admin panel can look |
| `PORTAL_PUBLIC_REFRESH_SECONDS` | `60` | Public page auto-refresh frequency |
| `PORTAL_RESOURCE_REFRESH_SECONDS` | `10` | Auto-refresh frequency of the resources page (admin, and public if enabled) |
| `PORTAL_WAITRESS_THREADS` | `12` | Request-handling threads for the production server (`serve_waitress.py`). Waitress's own default of 4 is easy to exhaust when several tabs auto-refresh at once |
| `PORTAL_BEHIND_PROXY` | `false` | Set `true` only if a reverse proxy sits in front (trusts its `X-Forwarded-*` headers) |
| `PORTAL_FORCE_HTTPS_COOKIES` | `false` | Set `true` once served over HTTPS, to mark the session cookie `Secure` |
| `PORTAL_DISCORD_WEBHOOK_URL` | *(blank = disabled)* | Discord webhook URL — get pinged on incident/maintenance events |
| `PORTAL_NTFY_URL` | *(blank = disabled)* | Full [ntfy](https://ntfy.sh) topic URL — same events, no Discord account needed |
| `PORTAL_SMTP_HOST` | *(blank = email disabled)* | SMTP server for the email channel (see [Email notifications](#email-notifications) below). Email only counts as set up once host, from-address and at least one recipient are all present |
| `PORTAL_SMTP_PORT` | `587` | SMTP port (`587` for STARTTLS, `465` for SSL, `25` for none) |
| `PORTAL_SMTP_SECURITY` | `starttls` | `starttls`, `ssl` (implicit TLS) or `none` (unencrypted — only for a server on the same machine/LAN). An unrecognised value falls back to `starttls`, never to plaintext |
| `PORTAL_SMTP_USERNAME` | *(blank)* | SMTP login, if your server needs one |
| `PORTAL_SMTP_PASSWORD` | *(blank)* | SMTP password. With Gmail and similar providers use an app password, not your account password |
| `PORTAL_SMTP_FROM` | *(blank)* | The address the mail is sent from |
| `PORTAL_SMTP_TO` | *(blank)* | Comma-separated recipients for incident/maintenance alerts. **A fallback only** — the recipient list is now edited in the browser at **Notifications → Channels**, and that list wins once you set it. Existing installs that only have this variable keep working |
| `PORTAL_SMTP_TIMEOUT_SECONDS` | `10` | How long to wait on the SMTP conversation |
| `PORTAL_SMTP_VERIFY_TLS` | `true` | Verify the mail server's TLS certificate and host name. Set `false` only for a local relay with a self-signed certificate or one addressed by IP |
| `PORTAL_DISCORD_BOT_TOKEN` | *(blank = disabled)* | Enables the optional Discord bot (see the [Daily Use / Admin Panel Guide](Daily-Use-Admin-Panel-Guide)) — requires `pip install discord.py` |
| `PORTAL_DISCORD_BOT_REFRESH_SECONDS` | `300` | How often the bot updates its presence / edits its tracked status messages |
| `PORTAL_DISCORD_BOT_GUILD_ID` | *(blank = global sync)* | Set to your server's ID for instant slash-command registration on a single-server bot |
| `PORTAL_BYPARR_TIMEOUT_SECONDS` | `30` | HTTP timeout for the Byparr integration's `/health` check specifically — it solves a real Cloudflare challenge before responding, so it needs longer than every other integration's 5s timeout |
| `PORTAL_SCHEDULER_TICK_SECONDS` | `30` | How often the scheduler looks for due tasks — the granularity floor for every task schedule. Each task's own schedule is set in the browser at `/admin/tasks`, not here |
| `PORTAL_JELLYFIN_AUTH_TIMEOUT_SECONDS` | `10` | HTTP timeout for the Jellyfin calls behind user accounts (the user list, and checking a password at sign-in). Longer than the 5s used for read-only health checks because someone is waiting on it — raise it if valid logins are reported as "couldn't reach Jellyfin" |
| `PORTAL_SEARCH_TIMEOUT_SECONDS` | `6` | HTTP timeout for unified search (Jellyfin and Seerr are asked while the visitor waits, so this is deliberately short — a slow backend shows "search is unavailable" instead of hanging the page) |
| `PORTAL_SEARCH_RATE_LIMIT` | `40` | How many search requests one signed-in visitor may make per window. Results appear while typing, so one search costs two or three requests |
| `PORTAL_SEARCH_RATE_WINDOW_SECONDS` | `60` | The window `PORTAL_SEARCH_RATE_LIMIT` is counted over |
| `PORTAL_UPDATE_CHECK_INTERVAL_SECONDS` | `21600` (6h) | How often the background thread asks GitHub whether there's a new release |
| `PORTAL_ENABLE_INAPP_UPDATE` | `true` | Set `false` to remove the admin panel's "Update now" button entirely (`update.py` over SSH still works) |

## Email notifications

Email is the third notification channel next to Discord and ntfy. It needs no extra
packages. Set `PORTAL_SMTP_HOST`, `PORTAL_SMTP_FROM` and (if your server needs a login)
`PORTAL_SMTP_USERNAME` / `PORTAL_SMTP_PASSWORD` in `.env`, restart, then open
**Notifications → Channels** in the admin panel: that page shows whether email is
configured, is where you enter **who receives the alerts**, and has a **Send test**
button. Typical setups:

| Provider type | `PORTAL_SMTP_PORT` | `PORTAL_SMTP_SECURITY` |
|---|---|---|
| Most providers (Gmail, Fastmail, ...) | `587` | `starttls` |
| Implicit-TLS providers | `465` | `ssl` |
| A relay on the same machine/LAN | `25` | `none` |

Since 2.0.0 the server's certificate and host name are **verified by default**. A relay
with a self-signed certificate, or one you address by IP, needs
`PORTAL_SMTP_VERIFY_TLS=false`, otherwise mail stops. Public providers need nothing.

The admin alert list on that page is separate from the per-user notifications visitors
set on their own account page: an address on the alert list always gets incident and
maintenance mail, whatever its owner's account settings say.
