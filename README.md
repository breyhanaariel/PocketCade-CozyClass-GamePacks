# PocketCade–CozyClass Game Packs

Public, data-only game package catalog for PocketCade and CozyClass.

This repository intentionally contains **no PocketCade application source code, executable Dart, or credentials**. Both host applications will consume a pinned, private, independently maintained compiled engine framework and load validated versioned game data from here. PocketCade retains its working local integration until Phase A validation; CozyClass full runtime integration is deferred. No host app source, learner/account data, secret, token, executable script or engine implementation belongs here.

## Development release policy

The current game definitions are milestone/test content and intentionally use pre-1.0 game versions such as `0.7.0-dev.1`. The package `schemaVersion` describes the JSON contract and is independent of the game's release version. Final production games will receive game version `1.0.0` only after PocketCade and the game content are complete and release-validated.

## Schema v2

Each canonical game definition now supplies:

- game identity, version, distribution, and trusted engine family
- mechanically meaningful rules such as target score, lives, timing, board/engine parameters, and game-specific content
- presentation roles such as player, collectible, hazard, and instructions
- progression metadata for Stars and achievements

The app validates package identity, version, engine family, required rules, presentation, and progression before promotion to the installed game. A failed update preserves the previous known-good install.

## Library

- 30 canonical game definitions
- 5 bundled/reference games
- 25 downloadable games
- SHA-256 integrity hashes in `catalog.json`
- installed downloadable games remain playable offline
- packages configure trusted PocketCade capabilities; they cannot ship arbitrary executable code

## Shared host compatibility — Phase A approved (2026-12-28)

Target: support shared, PocketCade-exclusive and CozyClass-exclusive packs using validated compatibility and required engine/API metadata. Pack content may include game rules, levels, approved presentation assets and audio, content translations and difficulty profiles. Only allowlisted compiled engine capabilities execute; applications retain their own UI, mascot, locale preferences, rewards and permissions. Host eligibility never grants access to private data. Schema v2 remains the existing compatibility baseline until a versioned replacement and migration have been validated. The current 30 definitions remain PocketCade content; this documentation does not declare them CozyClass-compatible.

Initial inventory check: all 30 package JSON files exist and their UTF-8 SHA-256 digests match catalog.json (5 bundled, 25 downloadable). All 30 catalog URLs currently use the historical repository name `PocketCade-Game-Packs`; PocketCade's download constant and release tooling also reference that former name. Reconcile URL migration with the consumer in A16, verify raw download and rollback before changing the live distribution catalog. No catalog entries, versions, package bytes, hashes or URLs have been changed by this documentation checkpoint. A19 is the consolidated cross-repository validation and A20 is formal owner acceptance.
