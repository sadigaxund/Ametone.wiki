# Android App With a Plugin-Only Server

The phone keeps its own library (its Music Folder); a server without a library adds effects, links and search to
Import. A saved track is rendered on the server and copied into the Music Folder.

1. Run a [Plugin-Only Server](Plugin-Only-Server).
2. In the app: Settings › Library › **Connect to a Server**, and enter its address. Settings › Library then says
   "Plugin Only" with that server's name; Disconnect goes back to the phone alone.
3. Import's Search card lists **This Phone** first, then the server's sources, then Files. Effects work as on a server.

The library, playlists, stats and Trash stay on the phone. When the server later gets a library of its own, the app
moves over to it by itself ([Android App With a Server](Android-App-With-a-Server)).

---
_This page is copied from [docs/guide/android-with-plugin-only-server.md](https://github.com/sadigaxund/Ametone/blob/feat/react-port/docs/guide/android-with-plugin-only-server.md) at each release._
