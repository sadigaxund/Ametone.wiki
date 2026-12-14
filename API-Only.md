# API Only

A server that answers the apps but shows no web page at its address: for a server reached only by the Android app,
the desktop app or a [Web Client](Web-Client) on another host. Shared lists' pages still open for guests.

Add one setting to any server ([Server](Server)):

```yaml
    environment:
      SAVE_DIRECTORY: /music
      SERVE_UI: "0"
```

The first-start card then shows in the app you connect with first (the Android app or a web client, on your home
network, with the setup code from the server's log). Or skip it: the admin from files
([Set Up From Files](Set-Up-From-Files)), or `AMETONE_AUTH=off` for a server that stays on your home network.

Writing your own client: `AMETONE_API_DOCS=1` turns on the API pages (`/docs`, `/redoc`, `/openapi.json`). `/config`
carries `api` (raised only by a change that breaks older clients) and `features`; a client should check both.

---
_This page is copied from [docs/guide/api-only.md](https://github.com/sadigaxund/Ametone/blob/feat/react-port/docs/guide/api-only.md) at each release._
