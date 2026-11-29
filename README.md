# Zunx server list (zunxclient.github.io/servers)

Put this `servers` folder in the root of the `zunxclient.github.io` GitHub Pages repository, so the page is
`https://zunxclient.github.io/servers/`. No build step, no Cloudflare.

Files: `index.html` (page), `servers.json` (the list), `zunx-logo.svg` / `favicon.svg` (Zunx logo), `demons-smp.png` (first server's logo).

To add a server, edit `servers.json`:

```json
{
  "name": "My Server",
  "ip": "play.example.com",
  "version": "1.21.4",
  "description": "Survival with friends",
  "logo": "my-server.png",
  "tags": ["Survival"],
  "status": "https://raw.githubusercontent.com/you/zunx-status/main/my-server.json"
}
```

`name` and `ip` are required. `logo` is an https link or a file in this folder. `status` is optional: the raw link of the file the
ZunxReward plugin writes to GitHub (online players / offline). Without it the page asks a public status service instead.

**Join button:** it opens `zunx://join?ip=...&version=...&name=...`. If Zunx Client does not open, the address is copied and a message
explains how to add it by hand. The launcher must register the `zunx://` link for the button to open it directly.

**Add your server button:** open `index.html`.

**Join and install (like Roblox):** pressing Join tries to open Zunx Client (`zunx://`). If it does not open, a small "Install Zunx Client" popup offers the download (smartlink ad in a new tab + the newest installer). Inside Zunx Client (the page is shown in a frame) Join talks to the launcher and there is no download and no ads. Banner ads (728x90 / 320x50 top, 300x250 in the popup) show only in a normal browser.

**Every release must include the installer named exactly `Zunx-Client-Setup.exe`** (copy and rename the built `Zunx-Client-Setup-x.x.x.exe` before uploading). The link `releases/latest/download/Zunx-Client-Setup.exe` then always gives the newest one and has no rate limit.

Preview the install popup: open the page with `#install` at the end (for example `.../servers/#install`).
