# Status Portal Wiki

Full documentation for [Status Portal](https://github.com/Adam4125-officiel/Status-Portal) — a personal status portal for a home server (Jellyfin, *Arr stack, Jellyseerr, SMB...), managed entirely from an admin panel in the browser, no Flask knowledge required.

The [README](https://github.com/Adam4125-officiel/Status-Portal#readme) has a quick start and the feature list, and the **[project website](https://adam4125-officiel.github.io/Status-Portal/)** has a visual overview with screenshots. This wiki covers everything else, in depth.

## Pages

- **[Installation & Setup](Installation-and-Setup)** — running it with native Python (recommended) or Docker, the session key, how long sign-ins last, publishing it beyond your LAN
- **[Configuration Reference](Configuration-Reference)** — every environment variable, its default, and what it does, plus email (SMTP) setup
- **[Daily Use / Admin Panel Guide](Daily-Use-Admin-Panel-Guide)** — every admin page: services, announcements, incidents, maintenance, reports, integrations, resources, system, updates & backups, logs, security, settings, the Discord bot, scheduled tasks, Jellyfin sign-in and the account page, search and requests, kiosk mode, the display device API, and two-factor authentication; plus admin search
- **[Writing messages (Markdown)](Writing-messages)** — formatting announcements, incidents and messages: lists, links, GitHub-style alerts, and how each looks on the page, in email and on Discord
- **[Updating & Rollback](Updating-and-Rollback)** — the three ways to update, stable vs. unstable channels, what's never overwritten, and how to roll back if something goes wrong
- **[Security Notes](Security-Notes)** — what's already in place (lockouts, headers, password rules), and what to add before exposing this beyond a VPN/LAN
- **[Project Structure](Project-Structure)** — a tour of the repo layout
- **[Testing](Testing)** — running the test suite, and what it covers
