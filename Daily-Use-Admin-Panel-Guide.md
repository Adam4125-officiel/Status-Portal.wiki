# Daily Use / Admin Panel Guide

Everything happens in `/admin`. Click **+ New** on either the Services or Integrations
list for a short wizard that asks whether you want a service, a status check, or both
created together (the common case for Jellyfin/*Arr/Jellyseerr).

The public site has up to four tabs: **Status** (announcements, services, incidents and
maintenance), **Server** (resources, VMs and Jellyfin activity — each part only if you
enabled it for the public), **Media activity** and **Practical info**. A tab only appears
when it has something it's allowed to show. The public page auto-refreshes on its own (see `PORTAL_PUBLIC_REFRESH_SECONDS` in the
[Configuration Reference](Configuration-Reference)), has a light/dark theme toggle, and its content
sections (services, incidents, resources, VMs...) can be reordered from Settings.

![The Services list in /admin](images/admin-dashboard-desktop.png)

**Finding your way around.** `/admin` opens on an **Overview**: a short list of things
that need attention (worst first) built from what the portal already knows. The menu is
grouped by what you're doing — *Status* (Services, Incidents, Maintenance), *Public
content* (Announcements, Info page, Settings), *Connections* (Integrations, User accounts,
Display device), *Notifications* (Channels, Discord bot, Per-user notifications, Seerr
approvals) and *System* (Resources & VMs, Scheduled tasks, Logs, System, Security,
Updates & backups). On a phone the menu collapses into a dropdown. The floating
**Search** button on every admin page searches the admin panel itself — type a setting's
name ("disk alert", "retention", "2fa") and it takes you straight to the page and field.

- **Services**: add/edit your services (Jellyfin, SMB...), with an optional main link
  (leave it blank to hide the public "Open" button), icon, status, group/category, and
  any number of extra links (Tailscale, LAN, external domain...). Turn on "auto-check"
  and give it a check URL to have it pinged automatically — any response counts as
  reachable (a 401/403 login prompt from a service that gates its UI behind Basic
  Auth still means it's up), only a 5xx or a failed connection counts against it. A
  502 specifically is treated as **down**, not degraded, unlike a plain 500/503/504 —
  it means whatever's in front of the service (reverse proxy, gateway) couldn't reach
  it at all. Optionally set a **slow threshold (ms)**: a healthy-but-slow response shows "Slow"
  instead of "Operational" (purely informational — it never opens an incident on its
  own). Optionally set a **startup grace period (seconds)**: status/response time are
  still recorded normally, but no automatic incident opens for that service until the
  grace period (since the portal itself started) has elapsed, so a slow-booting
  service doesn't get flagged down before it's even had a chance to start. Optionally
  set **retry attempts / seconds between retries**: if a check fails, it's retried
  that many times (spaced that many seconds apart) before being treated as actually
  down — handles a service that blips and recovers on its own within seconds/minutes
  without opening a spurious incident (0 retries = mark it down on the first failed
  check, the original behavior). A service that goes down (outside its grace period,
  after any configured retries) automatically gets an incident opened for it, and
  auto-resolved when it recovers. A service can also be marked to **exclude it from
  the overall status banner** — its own card still shows its real status, it just
  won't make the top-line "All services are operating normally" summary report an
  outage on its account. The public page shows a small badge on a service's card
  while it's mid-retry or still inside its startup grace period, so a visitor can
  tell the difference between "actually down" and "still figuring that out." Each
  service's card also shows a rolling **30-day uptime percentage** and a 90-day strip
  of daily uptime. A service can be checked **over HTTP or by opening a TCP port**
  (pick the *Check type*; use TCP for something that doesn't speak HTTP, such as an SMB
  share at `192.168.1.x:445` or a database). For services checked over HTTPS, a daily
  task reads the **TLS certificate** and sends one notification when fewer than N days
  are left (default 14, set under Settings → *TLS certificate warning*); the expiry
  date shows on the Services page.
  Optionally set an **API health check mode** (Off / Degrade / Down) — if this
  service has an enabled Integration linked to it (see Integrations below) with
  "Show on public" turned on, that integration's own API reachability gets folded
  into this service's displayed status too, not just shown as a separate sub-badge:
  e.g. "Down" if the web UI responds but the linked app's API doesn't. A new
  service's slow-threshold/grace/retry/auto-incident/API-health-mode fields start
  pre-filled from admin-configured defaults (Settings → Service defaults) instead of
  hardcoded values — pre-fill only, changing the defaults later never affects a
  service that already exists.
- **Announcements**: banner at the top of the public portal, written in Markdown — lists,
  headings, links, and GitHub-style alerts like `> [!WARNING]` (see [Writing messages](Writing-messages)).
  **Preview** buttons under the message show it on the page, as an email and on Discord
  before you publish.
  Each one can be **pinned** and can have an optional *Starts showing at* / *Stops
  showing at* time (UTC), so you can write one ahead of time or let it expire on its own;
  the list shows which are showing now. On the form you can also tick **Also send as a
  notification**: by **email** (to every signed-in visitor who has announcement emails
  on, see Per-user notifications) and/or as a **Discord channel post** (needs the bot
  and a channel ID set on Discord bot → servers). Leave both unticked for a plain
  banner. A **Send** button on each row re-sends it later, e.g. after fixing a typo.
  An announcement that isn't currently showing can't be sent.
- **Incidents**: history of outages/maintenance, with status
  (investigating → identified → monitoring → resolved), an optional description, and
  a per-incident timeline of updates you (or the health checker) post over time.
  An incident can cover **more than one service** — check as many as apply, or none
  for a general/site-wide notice. Descriptions and updates are Markdown too. Each
  open/resolve/update can push a Discord/ntfy/email notification if configured. When
  several services go down in the same check (a host crash, say), you get **one** alert
  listing them all, not one per service, and the recovery alert says how long each was
  down (see the [Configuration Reference](Configuration-Reference)). Old
  *resolved* incidents can be auto-hidden from the public page's initial view after a
  configurable number of days (Settings) — a still-open incident is never hidden
  regardless of age — with a "Load more incidents" button to page through full
  history.
- **Maintenance**: a window covers the services you tick and, optionally, a **target
  machine** (the host, or one of your VMs). A machine covers every service whose *Runs on*
  is that machine, worked out live: a service you map onto the VM later is covered too.
  For the host, **Include its VMs** (on by default) also covers everything on its VMs. The
  checklist is grouped by machine and tags what the chosen machine already covers
  *(via machine)*; **+30m / +1h / +2h / +4h** set the end from the start time. All times
  are UTC.
  - While a window is in progress its services show *maintenance*, their checks keep
    running but never open an incident, and nothing is written into the service itself,
    so overlapping windows just work.
  - **Maintenance now**: a one-click button on each VM row (*Resources & VMs*) and each
    service row (*Services*) starts a one-hour window right away.
  - **While it runs** you can still change its services and machine, **extend** it
    (+30m, +1h or any number of minutes — the public page shows an *Extended* badge and
    the original end, and one "maintenance extended" notification goes out), and post
    **progress updates** (Markdown, shown under the window on the public page, optionally
    notified like the start and end).
  - **Recurring**: *Maintenance → Recurring* turns a schedule (weekdays, a UTC start time,
    a duration, services and/or a machine) into ordinary windows for the next 7 days.
    Switch it off, skip the next occurrence, or edit it (future windows are remade).
    A fixed UTC time moves by an hour against your local time when daylight saving
    changes.
  - **Dependents**: a service that depends (directly or through others) on one in
    maintenance gets a *May be disrupted* note on its public card, in its own colour. It
    is only a note: its status, the overall status and incidents don't change. The parent
    is named only if that service shows its dependencies publicly.
  - Ended windows are never shown on the initial public page load, but are reachable via
    a "Show maintenance history" button (also respects the auto-hide age setting above).
- **Reports**: a public **"Report a problem"** link (in the footer, and on each
  service card to reference that specific service) lets a visitor flag something
  wrong, separate entirely from the incident/maintenance system above — an optional
  contact field, light anti-spam (no account/login needed to submit). Landed reports
  show up here with an unread-count badge in the nav, can be marked reviewed/resolved
  or deleted, and a "Create incident" button turns one into a proper incident
  (pre-filled title/description) in one click. Any service with an open (not yet
  resolved) report also shows a small "N open report(s)" indicator right on its
  public card, so it's visible at a glance which service has something pending —
  only a count, never the report's own text/contact info.
- **Integrations**: read-only status/log checks for Jellyfin, Jellyseerr, *Arr apps,
  Bazarr, Tdarr, Byparr, qBittorrent, and **Games Portal** (a sibling Steam-game-request
  project — see below). Optionally link one to a service, opt it into public
  display to show that service's API health on its public card, and/or let a failing
  check auto-open an incident on that service (off by default, to avoid noise from a
  flaky check). Tdarr and Byparr don't use an API key at all — leave that field blank
  for those two; qBittorrent logs in with a username/password instead of a key.
- **Resources**: CPU (with per-core breakdown and temperature, Windows only), memory,
  disks (auto-detected, with volume labels where available, and — Windows only —
  per-disk temperature and per-disk read/write throughput, replacing the old
  single system-wide I/O reading), network throughput, GPU (if `nvidia-ml-py` is
  installed, with temperature), and Hyper-V VM status (Windows only) — admin-only by
  default; choose exactly which of these to also show on the public page from
  Settings. CPU/disk temperature are best-effort even on Windows — some hardware
  doesn't expose them through the APIs used here, in which case they're just omitted
  rather than shown as zero. This page also has **Start/Restart/Stop buttons per
  detected VM** and **Restart/Shut down buttons for the host machine itself** — the
  host actions need a typed confirmation ("type RESTART/SHUTDOWN to confirm") given
  how destructive they are, and both are behind a fresh 2FA code if you've enabled
  two-factor authentication (see below), even if you're already logged in.
- **System**: separate from Resources above (that's the host machine's hardware,
  this is the portal's own process) — restart the whole app in place, or just the
  Discord bot's connection, without needing shell/SSH access to the machine. Same
  typed-confirmation and fresh-2FA-code protections as the host controls, since a
  full-app restart briefly takes the portal offline for everyone. This page also
  shows what the app is holding in memory (and whether each integration is
  currently reachable), with two cache buttons for when something looks stale after
  an update: one drops the server's caches and changes the address every file is
  requested at (so *every* visitor picks up the change), the other clears the cache
  of the browser you're sitting at, without digging through its settings.
- **About**: which version you're running, which one is available on your chosen
  channel, and a one-click **Update now** button (see [Updating & Rollback](Updating-and-Rollback)
  for how updates work, what's never overwritten, and how to roll one back).
  Also: where your database and logs actually live, your Python/OS version, and
  links to the repo, release notes and license. The update check runs in the
  background every 6 hours and can be turned off entirely; a failed check just
  says "couldn't check" and never affects the page.
- **High-load indicator**: a badge on the public page and (optionally) the Discord
  bot that lights up when CPU, disk I/O, or network exceed admin-configurable
  thresholds (Settings) — or, if a Jellyfin integration is configured, when Jellyfin
  reports an active transcode or a running background task (e.g. trickplay image
  extraction). Separately, the public page can also show **which** Jellyfin
  background tasks are currently running (its own "Jellyfin activity" section,
  toggle in Settings) regardless of whether the high-load thresholds are tripped.
- **Info page**: free text at the bottom of the page (SMB access, VPN, contact...).
- **Settings**: site name, the portal's **public address** (used only to put links
  back to the portal in emails, Discord posts and ntfy pushes), a custom **logo** (also used as the browser-tab favicon),
  per-cell public resource-monitor visibility, high-load thresholds, an auto-hide
  age threshold for old incidents/maintenance history, per-service defaults for the
  "New service" form, current health-check/refresh intervals, **kiosk mode** (below),
  whether push notifications are configured, and the **order the public page's
  sections appear in** (up/down buttons — the top status banner and footer always
  stay fixed).
- **Security**: the admin password (at least 12 characters), two-factor status, the
  session timeout, **Sign out all other sessions**, the notification and display API
  keys, and a short checklist of what's set up well and what isn't (HTTPS, proxy
  settings...).
- **Discord Bot**: a separate, optional real bot connection (not just a webhook) — see
  its own section below.
- **Two-factor authentication**: `/admin/2fa` — see its own section below.

Nothing to rebuild, nothing to redeploy: every change is in the database and visible
immediately (or within 60s max, the time it takes for the public page to auto-refresh).

Every timestamp on the public page (incidents, announcements, maintenance windows)
is shown in **the visitor's own local time**, not UTC — the server renders UTC and a
small script converts it in the browser, since the server has no way to know a
visitor's timezone. If JavaScript is unavailable, it falls back to showing the UTC
time with a "UTC" label instead of silently showing the wrong time.

An incident's timeline, as visitors see it on the public page:

![An incident with its timeline of updates](images/incident-detail-desktop.png)

Every alert is coloured by what it is about (red for down, green for recovered, purple
for maintenance...), on every channel: a styled email with a button back to the portal,
a coloured embed in Discord, and an ntfy push whose priority follows (an outage buzzes
louder than a recovery). The buttons and links need **Settings → Public page → Public
address of this portal**; without it alerts still go out, just without links.
**Preview every email and Discord message** at the bottom of the Channels page shows
them all with sample data, without sending anything.

If a service has **retries** set, they also apply to its linked integration's API check
(since 2.1.0): one slow API answer no longer opens an incident on its own. And a
per-user notification that fails to send (mail server or Discord down) is retried with
a growing delay for about three hours before it's given up on.

The Notification channels page (`/admin/notifications`), showing which push channels
are configured:

![Notification channels page](images/admin-notifications-desktop.png)

## Per-user notifications (optional, off by default)

Turned on from **Notifications → Per-user notifications**. Once enabled, a signed-in
visitor (see Jellyfin sign-in below) gets their own notification settings on their
**account page**: an email address and/or Discord user ID, and a checkbox per event
per channel — replies to their own problem reports, something they requested
becoming available, maintenance on any service, announcements the admin sends out,
Seerr events (approvals/declines/issues), and **game requests from Games Portal**, if
that integration is configured (see below). Each event/channel combination defaults
to on or off independently — the chatty ones (maintenance, Games Portal requests)
default off, the ones that are a direct reply to something the person did (their own
report, their own request) default on. An admin can also set the **portal-wide
default** for each toggle (for anyone who hasn't visited their account page yet) and,
separately, **force-apply** a value to everyone who already has, from the same
Per-user notifications page. Delivery happens on a short delay via a background task,
never from the action that triggered it, so nothing in the admin panel ever waits on
an email or a Discord DM actually being sent.

## External notification API (optional, off until a key is generated)

A second, small integration surface on **Notifications → Channels**: lets another app
on the *same server* deliver its own notifications through this portal's channels
above, instead of building its own Discord/email setup from scratch. Two endpoints,
guarded by one generated API key (view/regenerate from that page):

- `POST /api/notify/admin` — goes to the same admin channels (Discord webhook, ntfy,
  admin email list) any incident/maintenance alert already uses.
- `POST /api/notify/user` — queued for one signed-in visitor, subject to their own
  per-user notification preferences above.

This is what powers the **Games Portal** integration above: Games Portal calls these
two endpoints instead of running its own notification stack, using a key you generate
here and hand to it. If you're not running anything that needs this, there's nothing
to set up — no key means the API refuses every request.

## Discord Bot (optional, separate from the webhook notifications above)

`/admin/discord-bot` configures a real Discord bot connection that can:

- Update its own presence/status (e.g. "✅ All services up!") on a timer, and/or
- Respond to a `/status`-style **slash command** (name configurable) in any channel it
  can see, by posting a status summary laid out for phones: a headline saying what's
  wrong ("🔴 Sonarr is down"), problems first, every other service in two columns,
  services excluded from the overall status in their own *Not counted* group, times
  shown in each reader's own time zone ("down since 12 minutes ago"), the server's
  resources as a compact block in a second box, and link buttons to the status page
  when the public address is set — then keep **editing that same message**
  on a timer instead of posting a new one each time, to avoid spamming the channel.
  This survives an app restart: the tracked message id is stored in the database, not
  just in memory, so it keeps editing the same message rather than starting a new one.
- Respond to a fixed **`/snapshot`** command — a much shorter, one-shot (never
  tracked/edited) plain-text reply: just which services are down, if any, and the
  full detail of every currently open incident (title, description, status,
  affected service(s), start time, and every update posted so far).

Both `/status` and `/snapshot` share the same authorization: optionally restrict who
can use them (a comma/newline-separated list of Discord user IDs) — leave it blank
and anyone in the server can; and optionally restrict which channels they'll respond
in (a comma/newline-separated list of channel IDs, see "server/channel management"
below) — leave it blank and they respond in any channel the bot can see.

Everything else is independently toggleable, as is exactly what's included in the
`/status` message: services (each shown with its status — including "Slow" — and any
configured links), an always-visible **active incidents** section that stays until
resolved (separate from the capped recent-incidents list, so a long-running incident
can't scroll out of view), announcements, scheduled maintenance, an optional
high-load section, and resources — where CPU, memory, disks (now including
temperature/I/O where available), network, GPU, and VM status are each individually
checkable (all off by default, to keep the message short unless you opt specific
ones in).

**Server & channel management** (`/admin/discord-bot/guilds`, linked from the main
Discord Bot page): lists every server (guild) the bot is currently in and its text
channels, alongside the channel whitelist mentioned above — handy for grabbing the
exact channel IDs to allow without leaving Discord's own UI open in another tab.

**Server whitelist (security control, separate from the user allowlist above)**:
`/admin/discord-bot` also has an optional comma/newline-separated list of Discord
server (guild) IDs. If set, the bot automatically **leaves** any server it's in
whose ID isn't on the list — checked the moment it's invited to a new server, and
again on every reconnect, so removing a server from the list later still takes
effect. Leave it blank (the default) and the bot stays in any server it's invited
to. This is stronger than the channel/user allowlists: an unwanted server could
otherwise still see the bot's presence/status updates even if nobody there is
authorized to run a slash command.

Uses a slash command, not a legacy text/prefix command — Discord's own guidance is
that reading plain message text requires the privileged **Message Content** intent,
which a slash command doesn't need at all. Nothing to enable in the Developer Portal
beyond inviting the bot.

To enable it:

1. Create an application + bot at the [Discord Developer Portal](https://discord.com/developers/applications).
2. Invite it to your server with permission to view channels and send messages.
3. `pip install discord.py` — this is an **optional** dependency, not in
   `requirements.txt` (same idea as `nvidia-ml-py` for GPU monitoring: nothing else in
   this app needs it, so it isn't forced on everyone).
4. Set `PORTAL_DISCORD_BOT_TOKEN` in `.env`.
5. Optional but recommended if this bot only lives in one server: set
   `PORTAL_DISCORD_BOT_GUILD_ID` to that server's ID (enable Developer Mode in Discord's
   settings, then right-click the server icon → Copy Server ID) so the slash command
   registers instantly. Without it, the command still works, just via a global sync
   that can take up to an hour to first appear.
6. Restart the app.

Leave `PORTAL_DISCORD_BOT_TOKEN` blank (the default) to disable this feature entirely —
nothing related to it runs, and `discord.py` doesn't need to be installed at all.

**Verification status**: the `/snapshot` command has been confirmed working against a
real Discord server (the user tested it live and gave feedback that shaped its current
formatting). Slash-command registration and the command handler are therefore confirmed
working in practice, not just unit-tested. Still unconfirmed against a real server: the
guild whitelist's actual `guild.leave()` call, the server/channel management page's
gateway-cache snapshot, and the restart-survives-message-editing behavior for the
tracked `/status` message — all unit tested directly (mocked Discord objects), just not
yet exercised for real. If something doesn't work as expected, check the server console
first — every failure (bad token, sync error, a channel it can't access) is logged
there, and to `instance/logs/app.log`.

## Scheduled tasks

`/admin/tasks` is where the portal's own recurring background jobs live — modelled on
Jellyfin's own Scheduled Tasks page, and built as a general framework so future jobs
slot in without a new page each time.

Each task shows its **last run** (when, whether it succeeded, how long it took, and
the error message if it failed) and its **next scheduled run**, and gives you:

- an **enable/disable** toggle — a disabled task never runs on its own, but "Run now"
  still works;
- a **schedule**: either *every N minutes* or *once a day at a fixed time* (in UTC,
  because everything this portal stores is in UTC — a schedule that silently shifted
  with daylight saving would be worse than converting once);
- **Run now**, to force a run immediately without waiting for the next slot.

A task that fails is recorded here with its error and retried on its **next scheduled
run** — it never crashes the scheduler, and never blocks the other tasks (each run
gets its own thread). A task also never runs twice at once: hitting "Run now" while
it's already running tells you so instead of starting a second copy.

Everything is stored in the database, so schedules, on/off states and run history all
survive a restart.

Tasks on this page today: **Jellyfin user sync**, **Seerr contact sync**, **Per-user
notifications** (the delivery queue), **Media activity refresh**, **Seerr approval
check**, **App version check**, **Update check**, **Discord bot watchdog**, **Back up
the database** (daily 03:00 UTC, keeps the last 7 in `instance/db_backups/`), **Prune old
check results**, and **Check TLS certificate expiry**. They all share this page's
schedule, Run now and history.

![The Scheduled tasks page](images/admin-tasks-desktop.png)

## Jellyfin sign-in for visitors (optional, off by default)

Lets people sign in to the **public** page with their **Jellyfin** username and
password. This is entirely separate from your own admin login — a signed-in Jellyfin
user is a visitor with a name, not a junior admin, and cannot reach any page under
`/admin`.

**Setting it up** (Settings is at `/admin/users`):

1. Add a **Jellyfin integration** under Integrations if you don't already have one —
   that's where the server URL and API key live. There's deliberately no second copy
   of them, so there's only ever one answer to "where is your Jellyfin". (Get an API
   key from Jellyfin: Dashboard → API Keys → +.)
2. Go to **User accounts**, tick *"Allow visitors to sign in with their Jellyfin
   account"*, and save. If you have more than one Jellyfin integration, pick which
   one to authenticate against.
3. Go to **Scheduled tasks** and hit **Run now** on *Jellyfin user sync* to populate
   the user list immediately (otherwise it happens on its own within the hour).

A **Sign in** link then appears on the public page.

**What happens when Jellyfin is down** — worth understanding before you turn this on,
because it isn't quite what "cached user list" sounds like:

- **Signing in always asks Jellyfin.** The cached list is *never* used to check a
  password, because Jellyfin doesn't hand out password hashes over its API — there's
  simply nothing to check one against locally. Anything else would mean letting
  anyone in who types a username that appears in the list.
- **So a *new* sign-in during an outage is refused**, with a message that says the
  server can't be reached — not "wrong password", which would send you off resetting
  a password that was fine.
- **Everyone already signed in stays signed in.** Sessions are validated against the
  local cache, never against Jellyfin, so an outage never signs anybody out. Nobody
  new gets in; everybody already in stays in.
- **A failed sync changes nothing.** The previous user list is kept and the task
  retries on its next run.

**Removing someone's access** — two separate ways, for two different situations:

- **Block them from this portal only** (User accounts → the user list → *Block*).
  Everyone is allowed by default; blocking someone stops them signing in here and
  ends the session they're currently in, on their next page load. Their Jellyfin
  account is untouched — they can still watch things, they just can't use this
  portal. The block is remembered across user-list syncs, and follows the account
  rather than the name, so renaming themselves in Jellyfin doesn't get them back in.
- **Disable or delete them in Jellyfin.** The next sync picks that up on its own and
  their portal session ends the same way. Use this when you want their *media*
  access gone too.

The user list shows which of the two applies to each person, since they're fixed in
different places.

**What's stored**: a Jellyfin user's id, display name, and whether Jellyfin considers
them an administrator (kept as groundwork for future per-content visibility — it
grants nothing today). Passwords are passed straight to Jellyfin and never stored.
The access token Jellyfin returns at sign-in is immediately revoked and never kept,
so this portal doesn't pile up device entries in your Jellyfin dashboard.

**Gating "Report a problem"**: also on the User accounts page, *"Require a signed-in
Jellyfin user to submit a Report a problem"* (on by default, but only in effect once
sign-in is enabled — an install without Jellyfin sign-in behaves exactly as before).
Reports then carry the reporter's Jellyfin username, shown in the admin Reports list.

⚠️ **The catch, stated plainly**: with that gate on, if Jellyfin is down, someone who
has never signed in can't sign in — so they can't report the outage either, which is
one of the moments a status page is most useful. If you'd rather take the spam risk
than lose reports during an outage, turn the gate off; it's a single checkbox.

## The account page (for signed-in visitors)

Once someone is signed in, their name in the top-right corner is a link to
**their own account page**. It exists mostly to close the loop on problem reports,
which were previously a one-way street.

**Their reports.** Everything they've sent, newest first, each showing:

- **what's happened to it** — waiting to be looked at, being looked into, or closed;
- **whether an incident was opened from it**, including that incident's *current*
  status, so they can follow it as it progresses;
- **the conversation** — the admin's replies, and their own, with a box to add to it.

**A conversation, both ways.** On `/admin/reports` there's a reply box under each
report, and the reporter can reply back from their own account page — so a report
becomes a thread rather than a one-off message. It's visible to those two and nobody
else; the report's own text was never public either.

Each side gets told when the other has said something: the reporter gets a small dot
next to their name, and the admin's **Reports** tab badge counts unread replies as
well as new reports. Opening the page marks the other side's messages read. Messages
can't be edited after sending — a correction is just another message, rather than
text silently changing under someone who already read it.

A reply doesn't reopen a closed report: the badge tells you somebody said something,
and whether to reopen it is your call.

Reports submitted **anonymously** (before sign-in was enabled, or with the login gate
off) have no account to show a reply on, and the admin page says so rather than
letting you write into the void.

**Their settings:**

- **Theme** — Auto / Dark / Light, applying to *every* device they sign in on. The
  ☀️/🌙 button still works and takes priority on the device you press it; pressing it
  just updates this setting too. Nothing changes for visitors who aren't signed in.
- **Contact details** — pre-fills the contact box on the report form so they don't
  retype it each time.
- **Notification preferences** — only shown once the admin has turned on per-user
  notifications (see above): an email and/or Discord user ID, and a checkbox per
  event per channel (their own reports, requests, maintenance, announcements, Seerr
  events, and Games Portal requests if that's set up). If they also have a linked
  Jellyseerr/Overseerr account, their email/Discord ID here can be filled in
  automatically from it, and a "Use these details here" button copies it manually
  too — either direction, this portal's own copy and Seerr's stay in sync, since
  saving here writes back to Seerr as well.

## Two-factor authentication (optional, confirmed working)

`/admin/2fa` adds TOTP-based two-factor authentication to the admin login — works
with Google Authenticator, Authy, 1Password, or any standard authenticator app.
**Off by default and never required** — strongly recommended in the UI, especially
now that the admin panel can restart/shut down the host, but some people would
rather not use it, and that's fine.

To enable it:

1. Go to `/admin/2fa` → **Enable 2FA**.
2. Scan the QR code with your authenticator app (or enter the manual key shown
   below it if you can't scan).
3. Enter your **current password** and the 6-digit code it shows, to confirm you
   scanned it correctly.

Once enabled:

- **Login becomes two steps**: password, then a code. A wrong password never even
  reaches the code prompt; a wrong code doesn't get you in either. Wrong codes
  count against their own lockout budget (5 failed attempts, then a 5 minute
  cooldown), separate from wrong passwords, so nobody can lock you out by guessing at
  the login page.
- **Restarting or shutting down the host asks for a fresh code**, even if you're
  already logged in — a stolen or replayed session cookie alone isn't enough to
  trigger the single most destructive thing this app can do.
- **To disable it**, go back to `/admin/2fa` and enter a current code — this also
  requires proving you still have your device, not just being logged in.

**Lost your phone / it's broken and you can't produce a code at all?** 2FA has a
recovery path that's deliberately *not* a web page: create an empty file named
`RESET_2FA` inside this app's `instance/` folder (same folder as `portal.db`). The
next time anyone loads the login page, 2FA is disabled and the file deletes itself
— no restart needed, and it's a one-shot action, not a standing switch you could
forget to turn back off. This is on purpose: a "reset 2FA" button reachable purely
over the web would just be another secret to protect, whereas creating a file
requires actually being able to reach the host's filesystem (SSH, a file manager
over the network, physical/remote-desktop access) — a meaningfully different bar
than knowing the admin password.

Requires the `pyotp` and `qrcode` packages (both in `requirements.txt` — nothing
extra to install if you already ran `pip install -r requirements.txt`).

## Search and requests (for signed-in visitors)

When a Jellyfin integration and/or a Jellyseerr/Overseerr integration is set up, a
signed-in visitor gets a search box at the top of the **Media activity** tab. It
searches Jellyfin and Seerr together and shows results while they type (from three
characters). Each result says whether it's already in the library; anything that isn't
has a **Request** button, which first shows a confirmation page (which seasons, for a
series) before anything is sent to Seerr. Searching needs a signed-in visitor, is
rate-limited per person (`PORTAL_SEARCH_RATE_LIMIT`), and says "search is unavailable
right now" rather than "nothing found" if Jellyfin or Seerr can't be reached.

A request is made **as that person in Seerr**, so it follows your Seerr approval rules
and quotas. A visitor whose Jellyfin account isn't linked to a Seerr user can't request:
they're told to sign in to Seerr once with their Jellyfin account, or to ask you to
import them. Their account page also lists **Your requests** (the 10 most recent, older
ones folded away) with where each stands.

## Seerr approvals

`/admin/notifications/seerr` (**Notifications → Seerr approvals**) shows how many
Jellyseerr/Overseerr requests are waiting for you to approve — admin-only, never on the
public page — and can **send a Discord DM** to the people you list when a new one
arrives. It's off until you list user IDs (empty means nobody). It needs the Discord bot
running, and Discord only lets a bot DM someone who shares a server with it and allows
DMs from server members. The count refreshes via the *Seerr approval check* task, or
press **Check now**.

## Kiosk mode (optional, off by default)

A full-screen display for a wall-mounted TV or a spare tablet: no menu, no footer, one
view at a time, rotating on a timer. Turn it on under **Settings → Kiosk mode**, pick
how many seconds each view stays up (5–300) and which views rotate: **Services**,
**Incidents & maintenance**, **Announcements**, **Virtual machines**, **Server
resources**. Then open `http://<portal>/kiosk` in the display's browser (there's an
"Open kiosk display" link next to the setting; the public page doesn't advertise it).

- It only shows what a visitor could already see: a VM or resource view appears only if
  that part is enabled for the public page, and a view with nothing to show (no
  announcements, say) is skipped. With nothing ticked it falls back to Services.
- It updates itself in place without reloading, so the rotation never restarts. A view
  too tall for the screen scrolls to the bottom and back, so give long lists a longer slot.
- There's no theme button on the display; it follows that browser's saved theme or the
  OS setting. Set it once from the normal portal page in the same browser.
- While kiosk mode is off, `/kiosk` returns "not found".

## Display device API (Status-ESP, Jelly Portal plugin)

`/admin/device` (**Connections → Display device**) turns on a small, read-only JSON
summary at `GET /api/device/summary` for a dedicated status display. The primary use is
**Status-ESP**, firmware for a small ESP8266 screen (GeekMagic SmallTV); the **Jelly Portal**
Jellyfin plugin uses the same endpoint to show the portal's status inside Jellyfin. Both
live in their own repositories.

1. On the page, tick **Enable the display device API** and save — the first time this
   generates a key. It's a different key from the notification API's, and it can only
   read.
2. In the display's own web interface, enter the **portal address** (plain `http://`,
   your LAN address and port, e.g. `http://192.168.1.10:5000` — these displays can't do
   HTTPS), the **key**, and which parts to show.
3. To check it from a computer: `curl -H "X-Api-Key: YOUR_KEY" "http://192.168.1.10:5000/api/device/summary?sections=services,incidents"`.

The key goes in the `X-Api-Key` header only. While the API is off, or no key exists, the
address answers "not found" to everyone; a wrong key is refused. The answer is kept
small (a few KB) by design: sections are `services`, `incidents`, `maintenance`,
`announcements`, `resources` and, only when named, `vms`; optional parameters
(`services=all`, `resources=all`, `jellyfin=1`, `impact=1`, `detail=full`) ask for more —
`impact=1` adds the list of services that may be disrupted by a maintenance (`imp`), and
`detail=full` carries the maintenance extras (machine, extension, progress updates). The admin
page shows each one with a live example response. Unlike the public pages, it includes
resources and VMs even if you hide them from visitors — the key is what gates it, so treat
it like a password and keep it to a network you trust. **Regenerate key** invalidates the
old one at once; disabling keeps the key so the same device can reconnect later.

## Logs

**System → Logs** (`/admin/logs`) shows what the portal has written to `instance/logs/`:
background errors, the health-check loop, the bot, the updater. Choose how many entries
to show and a minimum level (so you can see only warnings and errors), switch on **Live**
to watch new entries arrive, and **Download full log** to get the file as a `.log`.
Tracebacks stay attached to the error that caused them. The log rotates daily and keeps
`PORTAL_LOG_RETENTION_DAYS` days (default 7); older days are listed as downloadable files.
Times are the server's own clock, not your browser's.

## Outside the page itself

- **Status badges**: `GET /badge.svg` (overall) and `GET /badge/<service-id>.svg`
  (per-service) — small embeddable SVG pills, handy in a GitHub README or another
  dashboard. Grab the exact URL from the "Badge" link next to each service in
  `/admin/services`. Public, no auth, no external service call.
- **RSS feed**: `GET /feed.xml` — incidents and announcements, for a feed reader instead
  of checking the page or setting up Discord/ntfy.
- **JSON status**: `GET /api/status` — the same data shown on the public page, as JSON.
