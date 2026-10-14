# Reverse Proxy

Watchparty 3.0 production sessions require an HTTPS browser URL. A reverse proxy terminates TLS and forwards the web app, REST calls, Socket.IO, and HLS traffic to the Watchparty process. Emby or Jellyfin can remain private behind it.

Use the same public hostname and path for the app and its APIs. Set `SESSION_COOKIE_SECURE=true`, an explicit public origin allowlist, `BEHIND_PROXY=true`, and trusted CIDRs for the actual proxy peers. See [Configuration](Configuration).

## Dedicated hostname or subpath

| Public URL | `APP_PREFIX` | `CORS_ALLOWED_ORIGINS` |
| --- | --- | --- |
| `https://watchparty.example.com/` | Empty | `https://watchparty.example.com` |
| `https://example.com/watchparty/` | `/watchparty` | `https://example.com` |

The origin never includes the path. Include a nondefault public port if you use one. Every viewer must use an allowed public origin, and the browser must receive the session cookie over HTTPS.

For a subpath, forward the prefix unchanged. `/watchparty/api/ready`, `/watchparty/socket.io/`, `/watchparty/hls/...`, and the SPA assets must all reach the app with `/watchparty` intact. Stripping it at the proxy produces 404s. Setting a prefix while serving the app at the hostname root has the same problem.

## Nginx example

This example uses a dedicated hostname and an Nginx instance that can reach Watchparty at `127.0.0.1:5000`. Replace the hostname, certificate paths, and upstream address. A proxy container normally uses the Watchparty service name on a shared Docker network instead of its own loopback address.

Place the map in Nginx's `http` context, outside the `server` block:

```nginx
map $http_upgrade $ewp_connection {
    default upgrade;
    '' close;
}

server {
    listen 443 ssl;
    server_name watchparty.example.com;
    ssl_certificate /etc/nginx/certs/watchparty.crt;
    ssl_certificate_key /etc/nginx/certs/watchparty.key;

    location / {
        proxy_pass http://127.0.0.1:5000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $ewp_connection;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 3600s;
        proxy_buffering off;
    }
}
```

Explicit upgrade headers permit the Socket.IO WebSocket connection. The read timeout avoids short proxy idle timeouts, and response buffering is disabled for streamed playback. These directives follow Nginx's [WebSocket proxying](https://nginx.org/en/docs/http/websocket.html) and [HTTP proxy module](https://nginx.org/en/docs/http/ngx_http_proxy_module.html) behavior.

### Subpath alternative

Set `APP_PREFIX=/watchparty` and use these locations in the TLS server instead of the root location:

```nginx
location = /watchparty {
    return 308 /watchparty/$is_args$args;
}

location /watchparty/ {
    proxy_pass http://127.0.0.1:5000;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $ewp_connection;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_read_timeout 3600s;
    proxy_buffering off;
}
```

The `proxy_pass` has no trailing URI component. Adding `/` after `:5000` replaces the matched location prefix and strips `/watchparty/`, contrary to the app's routing. See the [Nginx `proxy_pass` reference](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_pass).

FastAPI's `/docs`, `/redoc`, and `/openapi.json` endpoints remain at the hostname root in the current application. The subpath locations above do not expose them. Use a trusted backend connection for those tools, or explicitly route the root documentation endpoints if you intend to publish them. See [Developer Reference](Developer-Reference#rest-api).

## Trusted proxy addresses

`BEHIND_PROXY=true` describes your topology; `TRUSTED_PROXY_CIDRS` identifies the peers allowed to provide forwarded client addresses. The CIDRs must cover the TCP peers **as Watchparty sees them**, not the remote viewers.

The application examines the forwarded chain only when the connecting peer is trusted. It walks back through trusted proxies to the first untrusted address. Direct requests from other peers cannot select their rate-limit identity with a forged `X-Forwarded-For` header.

| Topology | What to verify |
| --- | --- |
| Proxy and source process on the same host | The peer may be loopback; use `127.0.0.1/32` or `::1/128` only when that is the actual connection. |
| Proxy container on a shared network | Identify the proxy's address or the narrow dedicated proxy subnet. Container addresses can change on recreation. |
| Host proxy calling a published Docker port | Docker forwarding may make the peer a bridge gateway. Check that topology before using a loopback CIDR. |
| Multiple proxy hops | Trust only the relevant proxy networks and configure each hop to maintain a valid client-address chain. |

A mismatched trust list can make every viewer share the proxy's rate-limit bucket. The symptom is several unrelated people hitting create, join, or reconnect limits together. Correct the peer trust and recreate Watchparty. Do not work around it by trusting `0.0.0.0/0` or disabling limits for the whole deployment.

Keep the backend port reachable only by your proxy or intended private network. Preserve the raw peer address at the application entrypoint: the supplied launcher disables Uvicorn proxy-header rewriting so the app can apply its own trust policy. Do not add a second unrestricted forwarded-header trust layer when replacing that launcher.

## Validate through the public URL

For a dedicated hostname:

```sh
curl -fsS https://watchparty.example.com/api/health
curl -fsS https://watchparty.example.com/api/ready
```

For a subpath:

```sh
curl -fsS https://example.com/watchparty/api/health
curl -fsS https://example.com/watchparty/api/ready
```

Require `ok` liveness and HTTP 200 `ready`. Then log in, create a party, join from a second device, and test Socket.IO reconnects, video segments, seeking, subtitles, and track changes through that same URL. A working home page alone does not prove that WebSocket or HLS routing works.

If the app keeps asking you to rejoin, check the browser URL, secure-cookie setting, public origin, stable session secret, and prefix before changing authentication. If liveness returns `setup_required`, fix the environment fields named in stderr. See [Troubleshooting](Troubleshooting).
