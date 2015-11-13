I read about Mozilla and Chromium HSTS preloaded lists...

[Mozilla HSTS preloaded list](https://developer.mozilla.org/en-US/docs/Web/Security/HTTP_strict_transport_security)

[Chromium HSTS preloaded list](https://chromium.googlesource.com/chromium/src/net/+/master/http/transport_security_state_static.json)

Maybe we can simplify our HSTS code to also not care for the port number ? (WDYT?)

Also, we should check that we only take HSTS into account when using correctly checked HTTPS connections.

Let's write a small script to import Mozilla and Chromium preloaded lists and generate our own.
WDYT ?
