# 9.4 Behind a reverse proxy on a subpath

The web client works from any path, not only the root. Behind a reverse proxy
that gives it a prefix — `https://shack.example/sdroxide/` — everything hangs
off the page's own address rather than the top of the host: the WebSocket, the
radio listing, the wasm bundle and the scripts beside it. So the two ways a
proxy can be configured both work, and neither needs anything from you:

- **The prefix is stripped before forwarding** (Caddy's `handle_path
  /sdroxide/*`, nginx's `proxy_pass` with a trailing slash). The server sees
  ordinary root-level requests; the page's own links are relative, so the
  browser puts the prefix back on its own.
- **The prefix is forwarded intact** (Caddy's plain `reverse_proxy`, nginx
  without the trailing slash). The server takes it off itself — every endpoint
  it serves is recognised at the end of a longer path, and the client's files
  are a flat directory, so anything above the file name can only be somebody's
  routing.

A Caddyfile for the second, which is the shorter one to write:

```
shack.example {
    reverse_proxy /sdroxide/* localhost:4950
}
```

The address works with or without the trailing slash. Sockets have to be
allowed through — most proxies do that by default, and Caddy needs nothing
said; anything that filters `Upgrade` and `Connection` headers has to pass them
or the page will load and then fail to connect.

Serving through HTTPS this way is also what gets the browser to hand over audio
and the microphone ([9.3](Section-9-3-audio-needs-a-secure-context#93-audio-needs-a-secure-context)).

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*
