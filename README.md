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

A16 catalog migration: all 30 canonical package bytes and catalog SHA-256 digests are unchanged (5 bundled/25 downloadable). Before publishing, all 30 new raw URLs returned byte-identical content using the GitHub connector. Only catalog URL prefixes were updated to the approved PocketCade-CozyClass-GamePacks repository. Existing installed packs and package versions remain unchanged; old-catalog URL normalization and offline/rollback regression are covered by the PocketCade candidate, pending A19 runtime validation. Existing schema v2 packs remain PocketCade content; no CozyClass compatibility or production acceptance is asserted. A20 remains formal owner acceptance.

## Optional character presentation — A17

A future versioned pack may provide `presentation.character` conforming to [character-presentation-v1.schema.json](schemas/character-presentation-v1.schema.json). Example: `{"version":1,"role":"player","poses":["idle","jump"],"scale":1,"anchorX":0.5,"anchorY":0.5}`. The host chooses actual characters, artwork, preferences and entitlement; role, pose requirements and visual anchors never change collision, score, education or difficulty. Unregistered poses resolve to registered idle. No executable code, user/learner data, private artwork paths or network credentials. Existing schema-v2 packs omit this optional field and remain byte-identical; no CozyClass pack is released or declared compatible by this addition. A19 validates the corresponding candidate.
