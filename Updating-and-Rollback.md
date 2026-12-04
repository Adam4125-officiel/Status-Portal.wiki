# Updating & Rollback

Three ways to update, in order of how little work they are. All three do the same thing
and **none of them ever touch `instance/` (your database and logs), `.env`, or
`static/uploads/` (your uploaded logo)**.

## The update script (recommended)

```bash
python update.py            # what am I running, is there something newer?
python update.py apply      # download, verify, back up, install
```

Then restart the portal. It works over SSH with no web UI involved, which is the
point — it's the tool for when something has gone wrong. It prints every step.

## The admin panel

`/admin/about` (**Updates & backups** in the menu) shows your version, the latest available one, and an **Update now**
button that does the same thing and then restarts the portal for you. It asks you
to type `UPDATE` to confirm, and for a fresh 2FA code if you have 2FA enabled —
the same protection as the host restart/shutdown controls, because installing new
code is at least as powerful.

## By hand, the way it always worked

1. Stop the running process (`Ctrl+C`, or stop the service/task).
2. Extract the new release zip over your existing `status-portal` folder.
3. Leave `instance/` alone. The release zip is built with `git archive`, which only
   includes files tracked in git, and `instance/portal.db` never has been one —
   extracting the zip simply cannot touch it.
4. `pip install -r requirements.txt` again, in case a dependency changed.
5. Start it back up.

No database migration step, no export/import, whichever route you take.

## Your data: backups and restore

The same **Updates & backups** page has **Database backup and restore**. *Download a
backup* gives you a zipped snapshot of `instance/portal.db` (it asks for a 2FA code if
you use 2FA); *Restore* replaces the current database with an uploaded backup, after
saving the current one to `instance/db_backups/` first, then restarts the portal. The
portal also makes its own daily backup there at 03:00 UTC and keeps the last 7 (the
**Back up the database** task on Scheduled tasks). Back up before a major update.

**Files a release drops.** Since 2.0.0 an update also removes files that a new release no
longer ships (each is backed up first and put back if you roll back). `.env`, `instance/`
and `static/uploads/` are never touched. If you update by hand, delete stale files
yourself or extract into a clean folder.

## Stable vs unstable

| Channel | What it offers |
|---|---|
| **stable** (default) | Final releases only. |
| unstable | Prereleases (`-rc.N`) too — cut for testing and **not yet confirmed working**. |

Change it at `/admin/about`, or `python update.py channel unstable`. It's a
release channel, not a git branch, on purpose: every release has a version number,
so the updater can tell whether you're behind, say what it's installing, and roll
back to a known point. A branch head has none of that.

## What's never overwritten

The list of files an update replaces comes from the release zip's own contents —
so it's a whitelist by construction, and it can only ever contain files that are
tracked in git. `instance/`, `.env` and `static/uploads/` are none of those. On top
of that, the updater explicitly refuses to run at all if a release archive is ever
found to contain one of those paths, rather than skipping it quietly.

## If an update goes wrong

Every update backs up each file it replaces, into
`instance/update_backups/<timestamp>/`.

```bash
python update.py list-backups
python update.py rollback                 # undo the last update
python update.py rollback --emergency     # same, but works when the app's own code won't even import
```

Failures **before** the restart — a bad download, a checksum mismatch, a file that
can't be replaced, a failed `pip install` — are rolled back automatically, on the
spot, and the portal keeps running the version it was already on.

Failures **after** the restart are on you to trigger the rollback, and that is a
real limitation rather than an oversight: once the process has restarted into the
new code, nothing from the old version is left running to notice that it didn't
come back. That's what `python update.py rollback` is for, and why the update
script exists independently of the web UI at all. If you want this automated,
that's a job for whatever already supervises the portal (a systemd unit with a
health check, a wrapper script) — deliberately not something this app ships,
because it would change how everyone launches it.

## Verification status

The in-app button has been confirmed working end to end on real Windows: an
installed `v1.5.0-rc.2` was updated to `v1.5.0-rc.3` from the admin panel, with the
portal serving and the Discord bot connected at the time — 90 files replaced, the
process restarted itself in place and came back on its own, and the database,
`.env` and uploaded logo were untouched. Rollback was then confirmed too. Not yet
confirmed: how a Task Scheduler entry reacts to the in-place restart, and the
Windows file-locking retry path (no file was ever locked during the real run, so
that code path simply hasn't had to fire yet).

## Security note

Auto-update is the biggest security surface this app has: it means someone who gets
into your admin panel can install and run arbitrary code on the host, permanently.
What's in place:

- The GitHub repository it downloads from is **hardcoded** and cannot be changed
  from the admin panel, an env var, or a CLI flag.
- HTTPS with certificate verification, always; the download URL's host is checked
  against a fixed allow-list both before the request and after redirects.
- The downloaded archive is checked against the size and SHA-256 that GitHub
  publishes for the release before a single file is replaced. Note what this is:
  an integrity check on the *transfer*, not proof of who published it — the bytes
  and the checksum come from the same place.
- The in-app button needs login + CSRF + a typed confirmation + a fresh 2FA code.

If you'd rather the admin panel could not do this at all, set
`PORTAL_ENABLE_INAPP_UPDATE=false`. That disables the button (`update.py` still
works over SSH). It's an env var, not a settings toggle, specifically so that
someone who has compromised the admin panel can't just switch it back on —
changing it needs filesystem access to the host and a restart.
