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

**Add your server button:** open `index.html` and set `DISCORD` (near the top of the script) to your Discord invite link.
