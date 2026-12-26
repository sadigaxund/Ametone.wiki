# Ametone Guide

Pick the setup that fits, follow its page, and come back here for the rest. These pages are copied to the project's
wiki at each release.

## Setups

| Setup | What you get | Page |
|---|---|---|
| A server | One server owns the library and serves the app to every browser, phone and computer. | [Server](Server) |
| A server without a library | Imports with effects and plugins, rendered on the server; the files go back to the device. | [Plugin-Only Server](Plugin-Only-Server) |
| A server for apps only | No web page at the server's address; the apps and share links still work. | [API Only](API-Only) |
| The desktop app on its own | A library in a folder on one computer; the app runs its own private server. | [Desktop App](Desktop-App) |
| The desktop app with a server | Your server's library on the computer, with copies kept for offline listening. | [Desktop App With a Server](Desktop-App-With-a-Server) |
| The Android app on its own | The music in one folder on the phone: play, tag and import, no server. | [Android App](Android-App) |
| The Android app with a server | Your server's library on the phone, beside the phone's own Music Folder. | [Android App With a Server](Android-App-With-a-Server) |
| The Android app with a plugin-only server | The phone's library, with the server's effects and plugins for imports. | [Android App With a Plugin-Only Server](Android-App-With-a-Plugin-Only-Server) |
| The web app on another host | The full app on a static site, asking for your server's address. | [Web Client](Web-Client) |

## Everything Else

- [HTTPS](HTTPS): when you need it, and three ways to get it (Cloudflare, Tailscale, your own domain).
- [Reaching the Server From Outside](Reaching-the-Server-From-Outside): a Cloudflare Tunnel, sign-in, share links and caching.
- [Set Up From Files](Set-Up-From-Files): the admin account and extra headers from files, no setup card.
- [Configuration](Configuration): every setting and environment variable.
- [Backup and Restore](Backup-and-Restore): what to keep, and how to bring it back.
- [Study](Study): the timer with rounds, breaks and radio.
- [Plugins](Plugins): links and search from source plugins, and [Writing a Plugin](Writing-a-Plugin).

## Words Used Here

- **Library**: your music folder. Its hidden `.ametone/` folder keeps each track's details, playlists, accounts,
  stats and share links. Back it up.
- **Cache**: working files, the database index, settings and plugins. Mostly rebuilt when lost; keep it as a volume
  ([Server](Server), Two Folders).
- **This Device**: copies a browser or app keeps for offline listening.

---
_This page is copied from [docs/guide/README.md](https://github.com/sadigaxund/Ametone/blob/v2026.12.28/docs/guide/README.md) at each release._
