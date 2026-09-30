# 9.1 Serve the web client

Builds that bundle the web UI (compiled with the `embed-web` feature, including
the packaged binaries) serve it automatically:

```
sdroxide --server
```

Then open a browser at:

```
http://HOST:4950/
```

The page connects back to the server over a WebSocket at `ws` beside itself —
the station's first radio, at `/ws` when the page is served from the root and
under the same prefix when it is not
([9.4](Section-9-4-behind-a-reverse-proxy-on-a-subpath#94-behind-a-reverse-proxy-on-a-subpath)). To open one of its other radios, add the roster id
to the page address:

```
http://HOST:4950/?radio=1
```

Two browser tabs on two different radios work the way two clients do; two tabs
on the *same* radio do not, since one client operates a radio at a time. The
station's radios and their ids are listed at `http://HOST:4950/radios`.

If you are running a build without the embedded web UI, point the server at a
trunk-built web directory:

```
sdroxide --server --web-root path/to/sdroxide-web/dist
```

---

*From the [User Manual](https://github.com/madmedicnl/sdroxide-brown/blob/main/docs/USER_MANUAL.md). [Home](Home).*
