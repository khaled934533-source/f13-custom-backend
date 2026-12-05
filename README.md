# KLAY Friday the 13th Backend

Rust/Axum + SQLite service containing a KLAY-local account API and a custom TCP lobby implementation.

## Compatibility status

This repository is **not yet a production-compatible backend for the original Friday the 13th: The Game clients**.

The custom TCP framing uses a KLAY-specific header (magic `KLAY`, version 1, big-endian message/request/payload fields) and JSON messages. There is no verified evidence here that the original PS4 or PS5 game uses this framing, message identifiers, or JSON payloads.

Not implemented or verified:
- PlayStation Network authentication or Sony-issued identity verification.
- Original-game matchmaking, game sessions, or game-server transport.
- The original game's complete API/protocol.
- DNS redirection or PlayStation client configuration.
- Official PSN trophy unlocking or platform entitlement changes.

The `/api/v1/auth/psn` and `/api/v1/protocol` routes return HTTP 501 instead of pretending to authenticate PSN users or returning fabricated protocol responses. `/api/v1/login` creates a KLAY-local account only. TCP authentication requires the matching KLAY account token issued by that endpoint.

## Implemented components

- HTTP health and database checks.
- KLAY-local account creation, session validation, heartbeat, and profile lookup.
- SQLite-backed lobby membership and ready-state operations in the custom TCP service.
- TCP session creation and leave operations use database transactions; TCP joins enforce the 8-player capacity atomically and promote a new host when the current host leaves.
- Transactional HTTP lobby creation and leave operations, including automatic host promotion and empty-lobby cleanup.
- Atomic lobby-capacity enforcement for HTTP joins (maximum 8 players), plus validation of requested capacity and lobby names.
- Authenticated HTTP lobby ready/unready endpoint with per-lobby ready-player counts, plus a host-only start endpoint that requires every member to be ready. Lobby joins and readiness changes are blocked after the lobby starts.
- Custom offline-match records and KLAY-local achievement records. Match-start events do not unlock achievements; client-reported completion records grant only the corresponding custom achievement. These records are not independently verified by the game server and are not official platform trophies.
- TCP frame codec regression tests.

These features operate within this custom protocol; they do not establish compatibility with the original game.

## Epic Online Services (EOS)

The planned online multiplayer layer is EOS Lobbies + EOS Sessions, with SQLite retained for KLAY-local records and the development fallback. See [docs/EOS_INTEGRATION.md](docs/EOS_INTEGRATION.md) for the architecture and delivery phases.

**EOS runtime integration is not implemented yet.** The EOS SDK must also be integrated into a compatible game client. Backend configuration alone cannot make an unmodified game client use EOS.

- Lobbies are intended for party formation, discovery, readiness, and owner migration.
- Sessions are intended to represent the actual playable match instance; dedicated servers must use Sessions.
- EOS Connect is the planned authentication path for EOS Game Services.
- EOS does not replace PSN authentication or establish compatibility with the original Friday the 13th client.

Copy `.env.example` as a local configuration reference and fill the public Product/Sandbox/Deployment identifiers from the EOS Developer Portal. Do not commit secrets or access tokens. EOS services have no royalty or hosting fees, but this does not mean the separate game server hosting is free.

## Environment

- `HOST` (default `0.0.0.0`)
- `PORT` (default `8080`)
- `DATABASE_URL` (SQLite URL; use a persistent mounted volume)
- `TCP_HOST` (default `0.0.0.0`)
- `TCP_PORT` (default `9000`)
- `PUBLIC_URL` (public HTTPS URL)
- `EOS_PRODUCT_ID`, `EOS_SANDBOX_ID`, `EOS_DEPLOYMENT_ID` (planned EOS client configuration; not consumed by the backend yet)

Do not use an ephemeral filesystem path for the production SQLite database. Configure a persistent volume and point `DATABASE_URL` at its mounted path. Back up the database before deployments or migrations.

## Local checks

```bash
cargo fmt --all -- --check
cargo check --all-targets
cargo test --all-targets
```

The HTTP service and custom TCP listener run as separate listeners in the same process. Hosting providers must support inbound TCP connections and expose the configured TCP port; an HTTPS web domain alone is insufficient.

## API overview

- `GET /`
- `GET /health`
- `GET /api/v1/database/status`
- `GET /api/v1/database_check`
- `POST /api/v1/login` — KLAY-local account only
- `POST /api/v1/session/heartbeat`
- `POST /api/v1/session/validate`
- `GET /api/v1/profiles/me`
- `GET /api/v1/lobbies`
- `POST /api/v1/lobbies/create`
- `GET /api/v1/lobbies/:lobby_id`
- `POST /api/v1/lobbies/:lobby_id/join`
- `POST /api/v1/lobbies/:lobby_id/ready` — authenticated ready/unready state
- `POST /api/v1/lobbies/:lobby_id/start` — host-only start; all members must be ready
- `POST /api/v1/lobbies/:lobby_id/leave`

A successful build, health check, or TCP socket connection proves only that the service is running. It does not prove that a PS4/PS5 game client can authenticate or join a match. Do not advertise console compatibility until protocol behavior is established from legitimate client/server traces and tested on target game versions.

## License

MIT
