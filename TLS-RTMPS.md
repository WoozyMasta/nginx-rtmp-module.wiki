# TLS / RTMPS

This fork adds outgoing TLS support for relay push connections, enabling
streams to be forwarded to platforms that require `rtmps://` (Facebook Live,
Kick, etc.).

## Requirements

nginx must be built with SSL support:

```shell
./configure --add-module=/path/to/nginx-rtmp-module \
            --with-http_ssl_module
```

Without `--with-http_ssl_module` the module compiles fine but `rtmps://` URLs
in `dynamic_push_arg` or `push` directives will produce a configuration error.

## Using RTMPS in dynamic push

Prefix the platform URL with `rtmps://` instead of `rtmp://`:

```nginx
application restream {
    live on;

    dynamic_push_arg fb   rtmps://live-api-s.facebook.com:443/rtmp;
    dynamic_push_arg kick rtmps://fa723fc1b171.global-contribute.live-video.net:443/app;
}
```

The module automatically:

1. Resolves the hostname and opens a TCP connection.
2. Performs a TLS handshake (TLS 1.2 / TLS 1.3).
3. Sets the SNI hostname for CDN-based platforms.
4. Runs the standard RTMP client handshake over the encrypted connection.

## Using RTMPS in static push

The `push` directive also supports `rtmps://`:

```nginx
application live {
    live on;
    push rtmps://live-api-s.facebook.com:443/rtmp/MY_STREAM_KEY;
}
```

## Certificate verification

Certificate verification is **disabled** for outgoing relay connections.
This is intentional: destination URLs are fixed in the administrator-controlled
nginx config, so the trust model is the same as a static `push` to a plain
RTMP server. There is no user-supplied URL that could be abused.

## TLS protocol versions

The outgoing TLS connection negotiates TLS 1.2 or TLS 1.3, depending on
what the platform supports. Older protocol versions (TLS 1.0, TLS 1.1,
SSLv3) are not offered.

## SNI (Server Name Indication)

The module automatically sets the SNI hostname from the URL so that CDN
platforms that host multiple services on a single IP address receive the
correct certificate.

## Known limitations

- Client certificate authentication is not supported.
- Certificate pinning is not supported.
- The reconnect behaviour on TLS errors follows the same logic as plain RTMP
  relay: the push is retried with the interval configured by `push_reconnect`.

## Supported RTMPS platforms

| Platform      | URL                                                              |
|---------------|------------------------------------------------------------------|
| Facebook Live | `rtmps://live-api-s.facebook.com:443/rtmp`                       |
| Kick          | `rtmps://fa723fc1b171.global-contribute.live-video.net:443/app`  |
| TikTok Live   | `rtmps://`... (check TikTok Live Studio for current URL)         |

> For platforms that still support plain RTMP (YouTube, Twitch, Trovo, VK)
> prefer `rtmp://` — it has lower overhead and the same security posture for
> server-to-server relay.
