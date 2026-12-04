# Writing messages (Markdown)

Everything you write in the admin panel is formatted with **Markdown**, the same syntax
GitHub uses: announcements, incident descriptions and updates, maintenance
descriptions, the info page, replies to problem reports, and direct messages to a
user. The release notes on *Updates & backups* are shown the same way.

You write it once and the portal shows it properly everywhere it goes: on the status
page, in emails, on Discord and in ntfy push notifications. Each box has a
**Formatting help** link back to this page and **Preview** buttons (*Page*, *Email*,
*Discord*, depending on where that text can end up) so you can check before you
publish or send.

## The basics

| You type | You get |
|---|---|
| `**bold**` | **bold** |
| `*italic*` | *italic* |
| `~~struck out~~` | ~~struck out~~ |
| `` `code` `` | `code` |
| `[the status page](https://status.example.com)` | a link with that text |
| `https://example.com` | a clickable link, as before |

**A new line is a new line.** You don't need a blank line or two spaces at the end like
in some Markdown editors, so everything written before Markdown support looks exactly
as it did.

## Lists

```
- Jellyfin – offline about 2 hours
- Requests – queued, processed afterwards
  - indent with two spaces for a sub-item

1. First step
2. Second step
```

## Headings

```
### When?
```

`#` to `######`, one to six levels. In a short announcement `###` is usually the right
size. (On Discord, headings inside a post show as bold text.)

## Quotes

```
> Subtitles are out of sync on episode 3
```

## Alerts

GitHub's coloured callout boxes. Start a quote with the type on its first line:

```
> [!WARNING]
> Downloads in progress will be paused, not lost.
```

| Type | Use it for |
|---|---|
| `[!NOTE]` | Useful information people should know |
| `[!TIP]` | Advice for doing something better |
| `[!IMPORTANT]` | Something people need to know |
| `[!WARNING]` | Something that needs attention now |
| `[!CAUTION]` | Something that could go wrong, or a risky action |

`[!CRITICAL]` works too, as another name for `[!CAUTION]` (GitHub itself has no such
type). The text can also go on the same line as the type: `> [!WARNING] Back at 16:00`.
In emails the box keeps its colour; on Discord and in push notifications it becomes a
quote starting with the matching emoji (⚠️ **Warning**).

## Tables and code blocks

```
| Service  | Down for |
|----------|----------|
| Jellyfin | 2 h      |
```

````
```
anything here is shown exactly as typed
```
````

On Discord a table is shown as a code block, since Discord has no tables.

## What isn't allowed, and why

- **No HTML.** `<b>`, `<script>`, `<img>`... are shown as the literal characters you
  typed. Whatever is written here is shown to every visitor, and the release notes come
  from the internet, so raw HTML is never passed through.
- **No pictures.** `![alt](https://…/picture.png)` becomes a link to the picture, never
  the picture itself. An email must never load anything from your server: it's usually
  behind Cloudflare Access, so the picture would be broken, and a loaded picture also
  tells the server who opened the email.
- **Links** must start with `http://`, `https://` or `mailto:`, or be a page of the
  portal itself like `/report`. Anything else stays plain text.

## Links back to the portal

Set **Settings → Public page → Public address of this portal** (for example
`https://status.example.com`). Emails then get a button ("Open the status page",
"Read the reply"), Discord posts get link buttons, ntfy notifications open the portal
when tapped, and a link like `[report it here](/report)` works outside the site too.
Left blank, everything still goes out, just without those links. The portal never
fetches anything from that address; it only puts it in links.

## Previewing everything at once

**Notifications → Channels → Preview every email and Discord message** shows every kind
of email the portal sends (outages, recoveries, maintenance, low disk, announcements,
replies, requests, direct messages), the live `/status` Discord message with your
current services, an admin alert and an announcement post. All of them use sample
text, and nothing is sent.
