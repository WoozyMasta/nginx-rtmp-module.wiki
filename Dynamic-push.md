# Dynamic Push

Dynamic push lets a single publisher restream to multiple platforms simultaneously
by passing stream keys as RTMP URL query arguments. No ffmpeg, shell scripts,
or HTTP callbacks are required.

## How it works

The admin pre-configures platform base URLs in `nginx.conf`. When a client
publishes, the module reads named query arguments from the publish URL and
creates a relay push to each configured platform whose argument is present.

The client controls **which platforms** receive the stream and **what stream key**
to use — but cannot override the destination host. Security is maintained
because upstream URLs are fixed in the nginx config.

## Client URL format

```txt
rtmp://your-server:1935/app/stream?yt=YOUTUBE_KEY&tw=TWITCH_KEY
```

Only the arguments that are present in the URL will trigger a push.
Arguments that are not configured are silently ignored.

## nginx.conf example

```nginx
rtmp {
    server {
        listen 1935;

        application restream {
            live on;
            record off;

            # Only allow your encoder to publish
            allow publish 192.168.0.0/24;
            deny  publish all;
            deny  play    all;

            # Map query arg names to platform RTMP base URLs.
            # The stream key comes from the client query arg value.
            dynamic_push_arg yt    rtmp://a.rtmp.youtube.com/live2;
            dynamic_push_arg tw    rtmp://live.twitch.tv/app;
            dynamic_push_arg trovo rtmp://livepush.trovo.live/live;
            dynamic_push_arg vk    rtmp://ovsu.mycdn.me/input;

            # RTMPS platforms (TLS outgoing relay)
            dynamic_push_arg fb    rtmps://live-api-s.facebook.com:443/rtmp;

            # Reject publish if no known arg is present (optional)
            dynamic_push_required off;

            # Reject publish if any requested platform fails to connect (optional)
            dynamic_push_strict off;

            # Maximum stream key length accepted from the client
            dynamic_push_key_max_len 256;
        }
    }
}
```

Publish from OBS or ffmpeg:

```shell
ffmpeg -re -i input.mp4 -c copy -f flv \
  "rtmp://your-server:1935/restream/live?yt=MY_YT_KEY&tw=MY_TW_KEY"
```

## Directives

### dynamic_push_arg

```txt
Syntax:  dynamic_push_arg <name> <rtmp://host/app> [nokey];
Default: —
Context: application
```

Maps a query argument name to a platform base URL. The URL must end at the
application level (`rtmp://host/app` or `rtmps://host/app`) — the stream key
is appended automatically from the client query arg value.

Multiple `dynamic_push_arg` directives are allowed. Each one defines an
independent push target.

The optional `nokey` flag changes the behaviour: instead of using the query
arg value as the stream key, the local stream name is used as the remote
play path. The argument still needs to be present in the client URL to activate
the push, but its value is ignored. Useful for services that do not require a
separate stream key:

```nginx
dynamic_push_arg local rtmp://127.0.0.1:1936/live nokey;
```

Activated by the client with any non-empty value: `?local=1`.

### dynamic_push_required

```txt
Syntax:  dynamic_push_required on | off;
Default: dynamic_push_required off;
Context: application
```

When `on`, the publish call is rejected if no configured argument is found
in the client URL. Useful for applications that should only accept streams
that include at least one push target.

### dynamic_push_strict

```txt
Syntax:  dynamic_push_strict on | off;
Default: dynamic_push_strict off;
Context: application
```

When `on`, the publish call is rejected if any requested platform push fails
to connect. By default (`off`) a failed push is logged and the stream continues.

### dynamic_push_key_max_len

```txt
Syntax:  dynamic_push_key_max_len <size>;
Default: dynamic_push_key_max_len 512;
Context: application
```

Maximum byte length of a stream key accepted from the client. Keys that
exceed this limit or contain unsafe characters are rejected.

Allowed characters in a key: `A-Z a-z 0-9 _ - /`

Rejected patterns:

- Length 0 or greater than `key_max_len`
- Any character outside the allowed set
- The substring `://` (SSRF protection)

## Supported platforms

Plain RTMP (supported):

| Arg   | Platform   | Base URL                              |
|-------|------------|---------------------------------------|
| `yt`  | YouTube    | `rtmp://a.rtmp.youtube.com/live2`     |
| `tw`  | Twitch     | `rtmp://live.twitch.tv/app`           |
| `trovo` | Trovo    | `rtmp://livepush.trovo.live/live`     |
| `vk`  | VK Video   | `rtmp://ovsu.mycdn.me/input`          |
| `afr` | AfreecaTV  | `rtmp://stream.afreecatv.com/live`    |

RTMPS / TLS (supported via built-in TLS relay):

| Arg   | Platform       | Base URL                                          |
|-------|----------------|---------------------------------------------------|
| `fb`  | Facebook Live  | `rtmps://live-api-s.facebook.com:443/rtmp`        |
| `kick`| Kick           | `rtmps://fa723fc1b171.global-contribute.live-video.net:443/app` |

> **Note:** RTMPS support requires nginx built with `--with-http_ssl_module`
> (or `--with-stream_ssl_module`). Certificate verification is disabled for
> outgoing relay because upstream URLs are fixed in the admin-controlled
> nginx config.

## Security model

- The client supplies **stream keys only** — it cannot change the destination host.
- Keys are validated against an allowlist of characters before use.
- The substring `://` is explicitly rejected to prevent SSRF via path traversal.
- Use `allow publish` / `deny publish` to restrict which encoders can publish.
