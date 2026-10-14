# Developer Reference

Watchparty 3.0 uses a Python 3.12 FastAPI backend, a Vue 3/TypeScript frontend, Socket.IO for room events, and provider adapters for Emby and Jellyfin. The backend serves the compiled frontend and proxies authenticated HLS playback. Run one application worker; process-local room and grant state is not shared across workers or replicas.

The current 3.0 implementation and linked contracts are on [the `3.0-dev` branch](https://github.com/Oratorian/emby-watchparty/tree/3.0-dev). Match a client to the source and runtime version you deploy, especially during beta testing.

## Code and contracts

| Area | Source |
| --- | --- |
| Application factory, routes, session middleware, launcher | [backend/app.py](https://github.com/Oratorian/emby-watchparty/blob/3.0-dev/backend/app.py) |
| Media-server abstraction and playback plans | [backend/src/providers](https://github.com/Oratorian/emby-watchparty/tree/3.0-dev/backend/src/providers) |
| REST models and current media routes | [v2 models](https://github.com/Oratorian/emby-watchparty/blob/3.0-dev/backend/src/v2_schemas.py), [v2 router](https://github.com/Oratorian/emby-watchparty/blob/3.0-dev/backend/src/routers/v2.py) |
| Frontend REST contract | [api.generated.ts](https://github.com/Oratorian/emby-watchparty/blob/3.0-dev/frontend/src/types/api.generated.ts) |
| Socket payload models and event registry | [socket_protocol.py](https://github.com/Oratorian/emby-watchparty/blob/3.0-dev/backend/src/socket_protocol.py) |
| Generated Socket.IO contracts | [socket-events.schema.json](https://github.com/Oratorian/emby-watchparty/blob/3.0-dev/backend/socket-events.schema.json), [socket.generated.ts](https://github.com/Oratorian/emby-watchparty/blob/3.0-dev/frontend/src/types/socket.generated.ts) |
| Deployment environment and platform artifacts | [deploy/schema.json](https://github.com/Oratorian/emby-watchparty/blob/3.0-dev/deploy/schema.json) |

Use the current code, generated contracts, and running OpenAPI document for exact payload fields. The [Socket.IO overview](SOCKET_API) explains the lifecycle and permissions; historical prose is not a compatibility contract.

## REST API

A configured running instance exposes:

- `/docs` for Swagger UI.
- `/redoc` for the alternate documentation view.
- `/openapi.json` for the machine-readable contract.

These FastAPI documentation endpoints remain at the hostname root in the current implementation, even when application and API routes use `APP_PREFIX`. A proxy that forwards only `/watchparty/` therefore does not expose `/docs`, `/redoc`, or `/openapi.json`. Access them through a trusted backend connection or explicitly route those root endpoints if you intend to publish them. Invalid boot configuration does not serve these tools; resolve `setup_required` first.

`/api/v2` is the canonical media surface: provider identity, library queries, item details, search, stream catalogs, subtitles, images, playlists, and host authentication. The old media/auth equivalents under `/api` were removed in 3.0, with no redirect or alias.

Party, admin, avatar, quality, version, health, readiness, and HLS APIs retain their existing families. See [Migration to 3.0](Migration-to-3.0#scripts-and-third-party-clients) before updating scripts; adding `/v2` blindly to every route is incorrect.

## Authentication and streams

Joining through the party REST flow establishes the signed, party-bound `ewp_session` cookie. Browser REST requests and the Socket.IO handshake must send it. A stable `client_id` identifies a returning browser, but knowing an ID is not proof of host or administrator authority.

Host authentication goes through `/api/v2/auth/login` against the configured provider. Host authority also requires the server-issued session grant. Administrator credentials/tokens are retained server-side with opaque session handles in cookies. A signed cookie is not encrypted, so custom clients must not put upstream credentials into its payload.

HLS playback requires both the party session and its appropriate per-viewer stream grant/token. Use the URLs returned by the playback flow. Do not manufacture media-server URLs, treat an HLS URL as a standalone public credential, or post token-bearing URLs into issues.

Absolute room time and stream-relative player time differ after mid-video joins or seeks. Stream offsets and the party clock matter when implementing sync. [Socket.IO API](SOCKET_API#recovery-and-synchronization-details) covers that distinction.

## Local Docker development

The source checkout has a separate development Compose file. It builds the checkout, publishes on loopback, and uses development defaults. It is not the production deployment example.

Set `MEDIA_SERVER_TYPE`, `MEDIA_SERVER_URL`, and `MEDIA_SERVER_API_KEY` for your test server in an untracked `.env`. Create a valid `config.json` file and storage directories if this is a fresh checkout; preserve them if they already exist. Then:

```sh
docker compose -f docker-compose.dev.yml up --build
```

Use `docker-compose.yml.example` and [Docker Compose](Deployment-Docker-Compose) for a production deployment. A retained `.env` can override development defaults, so check its mode, cookie setting, prefix, and retired field names.

## Source development

Use Python **3.12.x**, matching the hashed requirements lock and `pyproject.toml`. The project range excludes Python 3.13. Build with Node **24** to match CI, or another version accepted by `frontend/package.json`: the Node 20 line from 20.19, or Node 22.12 and newer.

From the candidate source checkout, create a fresh environment rather than reusing a 2.x virtual environment:

```sh
python3.12 -m venv .venv-3
. .venv-3/bin/activate
python -m pip install -r requirements.txt
cd frontend
npm ci
npm run build
cd ..
```

The frontend build emits into `backend/static`, which the backend serves. On Windows, use a Python 3.12 interpreter and `.venv-3\Scripts\Activate.ps1`; source-based Windows use is a best-effort development convenience.

For plain-HTTP local development, set these values along with the provider URL/key and a stable development session secret:

```dotenv
APP_ENV=development
WATCH_PARTY_BIND=127.0.0.1
WATCH_PARTY_PORT=5000
SESSION_COOKIE_SECURE=false
CORS_ALLOWED_ORIGINS=http://127.0.0.1:5000,http://localhost:5000
BEHIND_PROXY=false
TRUSTED_PROXY_CIDRS=
APP_PREFIX=
ENABLE_HLS_TOKEN_VALIDATION=true
```

Run preflight, resolve its report, and start the source launcher:

```sh
python -m backend.migration_preflight --target development --deployment source
python -m backend.app
```

Keep local development restricted to a trusted interface. Production has the different requirements documented in [Configuration](Configuration) and [Reverse Proxy](Reverse-Proxy).

## Contributor checks

Install `requirements-dev.txt` for Python development checks. The project CI checks that generated REST, Socket.IO, and deployment contracts match their sources:

```sh
python scripts/generate_openapi_types.py --check
python scripts/generate_socket_types.py --check
python scripts/generate_deployment_artifacts.py --check
```

Frontend checks include:

```sh
cd frontend
npm run type-check
npm run test:unit
npm run build
```

The repository also has browser tests and a fake-media-server playback gate. Use the checkout's [CI workflow](https://github.com/Oratorian/emby-watchparty/blob/3.0-dev/.github/workflows/ci.yml) for its current prerequisites and commands. Automated playback checks do not establish real media-server, hardware-encoder, physical iOS-device, or public-proxy behavior.
