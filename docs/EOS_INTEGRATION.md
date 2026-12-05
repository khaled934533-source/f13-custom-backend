# EOS integration plan

## Goal

Add Epic Online Services (EOS) as the online discovery and multiplayer coordination layer while retaining SQLite for KLAY-owned records and a controlled fallback during development.

This document is an implementation plan, not a claim that EOS is already connected.

## Target architecture

1. The game client integrates the EOS SDK and initializes the configured Product, Sandbox, and Deployment.
2. The client authenticates through the EOS Connect Interface using an identity provider supported and configured for the product.
3. EOS Lobbies handles pre-match groups: create, search, join, leave, member attributes, ready state, and lobby-owner migration.
4. EOS Sessions represents the actual playable game instance. A dedicated server must register and manage a session; it must not use EOS Lobbies as a substitute for a dedicated-server session.
5. The Rust/Axum service remains responsible for KLAY-specific profile data, custom records, and SQLite persistence. It must not invent EOS identities or claim that a local KLAY token is an EOS credential.

## Lobby-to-session flow

- A client signs in with EOS Connect.
- The party creates or joins an EOS Lobby.
- Members exchange readiness and match options through lobby attributes.
- The match host/dedicated server creates or registers an EOS Session.
- The lobby shares the session identifier and approved connection metadata with its members.
- Clients join the EOS Session and connect to the actual game server using the game's supported transport.
- When the match ends, the session is ended/destroyed and the lobby is left or retained according to the game's party flow.

## Credentials and configuration

The client build needs the non-secret EOS identifiers supplied by the product's Developer Portal:

- `EOS_PRODUCT_ID`
- `EOS_SANDBOX_ID`
- `EOS_DEPLOYMENT_ID]

Do not commit client secrets, server secrets, access tokens, or private keys. Keep any server-only credentials in the hosting provider's secret environment settings. Never ship a server secret inside a game client.

## Important platform boundary

EOS SDK integration must be present in the game client (or a supported game integration layer). Adding environment variables or HTTP routes to this Rust backend cannot make an unmodified PlayStation game client use EOS.

Console SDK access is subject to Epic Developer Portal access and platform-holder requirements. EOS support does not replace PlayStation Network authentication, game-client protocol compatibility, or platform certification.

## Delivery phases

1. Keep the existing SQLite lobby implementation as a development fallback.
2. Configure an EOS product, sandbox, and deployment in the Developer Portal.
3. Integrate EOS Connect and Lobbies into a compatible game client and verify sign-in, create, search, join, leave, and owner migration.
4. Integrate EOS Sessions for actual match instances and verify registration, join, start, end, and cleanup.
5. Add a trusted backend boundary for any server-authoritative operations; validate identity and authorization rather than trusting client-supplied user IDs.
6. Run multiplayer tests with separate clients and confirm that the target platform/client is genuinely supported.

## Verification status

- SQLite KLAY lobby backend: implemented in this repository.
- EOS runtime integration: not implemented yet.
- EOS product identifiers are managed in the Developer Portal and supplied through the deployment environment; no credential values are stored in this repository.
- PS4/PS5 game-client compatibility: not verified.
