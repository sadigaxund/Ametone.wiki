# Web Client

The full web app on any static host (Cloudflare Pages, GitHub Pages, a plain web server), pointed at your server. Use
it when the server shows no page of its own ([API Only](API-Only)), or to keep the page on a separate address.

```sh
git clone https://github.com/sadigaxund/Ametone.git && cd Ametone/frontend
npm ci && npm run build:client    # writes dist-client/
```

Upload `dist-client/`. The page asks for your server's address on its sign-in page and signs in like the Android app.
Offline copies belong to the static site's address.

The server must be on HTTPS (a page on HTTPS cannot reach a plain http address): see
[Reaching the Server From Outside](Reaching-the-Server-From-Outside). Cloudflare Access in front of the server stops the client (it cannot
pass Access's login page), so let Ametone through it as described there.

Keys, and moving with the arrows after Tab: [Keyboard](Server#keyboard).

---
_This page is copied from [docs/guide/web-client.md](https://github.com/sadigaxund/Ametone/blob/v2026.12.23/docs/guide/web-client.md) at each release._
