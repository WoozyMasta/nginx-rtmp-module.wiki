# Dynamic Exec

Dynamic exec lets a single publisher trigger conditional transcoding
to multiple platforms simultaneously
by passing stream keys as RTMP URL query arguments.
Each configured key maps to its own external command (typically ffmpeg).
Only the commands whose keys are present in the publish URL are started.

## How it works

The admin pre-configures `dynamic_exec_arg` rules in `nginx.conf`.
Each rule binds a query argument name to a shell command template.
When a client publishes, the module reads the query arguments from
the publish URL and spawns the process for every rule whose key is present.
The process receives the resolved command line with variables substituted.
When the stream ends (or the publisher disconnects),
all spawned processes are killed with `SIGKILL`.

The client controls **which platforms** receive the transcoded stream and
**what stream key** to use — but cannot override the destination host or alter
the ffmpeg parameters. Security is maintained because the command templates
are fixed in the nginx config.

## Client URL format

```txt
rtmp://your-server:1935/live/stream?tw=TWITCH_KEY&kk=KICK_KEY
```

Only the arguments that are present in the URL will trigger a process.
Arguments that are not configured are silently ignored.

## Variables

The following variables are substituted in command arguments at publish time:

| Variable | Value                                            |
|----------|--------------------------------------------------|
| `$value` | Value of the matched query argument (stream key) |
| `$name`  | Stream name                                      |
| `$app`   | Application name                                 |
| `$args`  | Full query string                                |

Standard session variables available via `ngx_rtmp_eval_session` (e.g. `$addr`,
`$flashver`, `$swfurl`, `$tcurl`, `$pageurl`) are also substituted.

## nginx.conf example

```nginx
rtmp {
    server {
        listen 1935;

        application live {
            live on;
            record off;

            # Only allow your encoder to publish
            allow publish 192.168.0.0/24;
            deny  publish all;
            deny  play    all;

            # Spawn ffmpeg → Twitch only when ?tw=KEY is present
            dynamic_exec_arg tw /usr/bin/ffmpeg
                -loglevel warning
                -i rtmp://127.0.0.1:1935/live/$name
                -c:v libx264 -preset veryfast
                -b:v 5500k -maxrate 5500k -bufsize 11000k
                -vf scale=1920:1080 -r 60
                -c:a aac -b:a 160k -ar 48000
                -f flv rtmp://live.twitch.tv/app/$value;

            # Spawn ffmpeg → Kick only when ?kk=KEY is present
            dynamic_exec_arg kk /usr/bin/ffmpeg
                -loglevel warning
                -i rtmp://127.0.0.1:1935/live/$name
                -c:v libx264 -preset veryfast
                -b:v 3500k -maxrate 3500k -bufsize 7000k
                -vf scale=1280:720 -r 30
                -c:a aac -b:a 128k -ar 48000
                -f flv rtmps://ingest.global-contribute.live-video.net/app/$value;

            # Spawn ffmpeg → YouTube only when ?yt=KEY is present
            dynamic_exec_arg yt /usr/bin/ffmpeg
                -loglevel warning
                -i rtmp://127.0.0.1:1935/live/$name
                -c:v libx264 -preset veryfast
                -b:v 4500k -maxrate 4500k -bufsize 9000k
                -vf scale=1920:1080 -r 30
                -c:a aac -b:a 128k -ar 44100
                -f flv rtmp://a.rtmp.youtube.com/live2/$value;
        }
    }
}
```

Publish from OBS or ffmpeg, activating Twitch and Kick at once:

```shell
ffmpeg -re -i input.mp4 -c copy -f flv \
  "rtmp://your-server:1935/live/stream?tw=MY_TW_KEY&kk=MY_KK_KEY"
```

## Directives

### dynamic_exec_arg

```txt
Syntax:  dynamic_exec_arg <key> <command> [arg ...];
Default: —
Context: application
```

Maps a query argument name to a command. When a client publishes with that
argument present, the command is spawned with variables substituted. The
process is killed when the stream ends.

Multiple `dynamic_exec_arg` directives are allowed. Each defines an
independent process triggered only when its key is matched.

`<key>` — query argument name to check in the publish URL.  
`<command>` — path to the executable (absolute or searched in `PATH`).  
`[arg ...]` — zero or more arguments passed to the command; `$variable`
substitution is applied to each token.

## Comparison with exec / exec_push

| Feature                        | `exec` / `exec_push`     | `dynamic_exec_arg`               |
|--------------------------------|--------------------------|----------------------------------|
| Trigger                        | Every publish            | Only when query arg is present   |
| Command selection              | Fixed at config time     | Per publish, per client arg      |
| Stream key in command          | Manual via `$args`       | `$value` — matched arg value     |
| Multiple independent processes | One command per directive | One process per matched key      |
| Respawn on exit                | Configurable             | No (not supported)               |
| Windows support                | No                       | No                               |

## Comparison with dynamic_push_arg

| Feature            | `dynamic_push_arg`               | `dynamic_exec_arg`                  |
|--------------------|----------------------------------|-------------------------------------|
| What it does       | RTMP relay push (no transcoding) | Spawns external process (e.g. ffmpeg) |
| Transcoding        | No                               | Yes — full ffmpeg pipeline          |
| CPU usage          | Minimal                          | High (encoding)                     |
| Use case           | Direct restream, same quality    | Transcode to platform specs         |

Both can be used together in the same `application {}` block.

## Process lifecycle

- A process is spawned for each matched key when `publish` fires.
- On republish (same session, new publish call), previously spawned processes
  for this session are killed before new ones are started.
- On `close_stream` (disconnect), all processes spawned for that session are
  killed with `SIGKILL`.
- On Linux, `prctl(PR_SET_PDEATHSIG, SIGKILL)` is set so the child is killed
  automatically if the nginx worker dies unexpectedly.
- If the child exits on its own (e.g. ffmpeg error), the pipe-based monitor
  detects it and marks the process inactive — no double-kill on disconnect.

## Platform notes

- Requires a POSIX system: Linux, FreeBSD, macOS.
- Not supported on Windows (directive is parsed but no processes are started).
- For RTMPS destinations, ffmpeg must be built with TLS support.
