# RPG developer authoring contract

The six bounded developer scenarios in reference_scenarios.json are authoritative data only. Copy an entry as a starter, assign a unique namespaced world ID, preserve all locale keys, and validate before publication. World v1 remains compatible; adventure v2 adds optional systems v1 and story. Existing map-only fixtures are historical.

- Systems: classes (health/energy/attack), skills with class and prerequisites and point costs, stack-limited items with equipment/consumable powers, recipes, containers, NPC region/day/night coordinates and availability, party relationship thresholds, quest event goals/prerequisites/exclusive branch IDs, and conditional calendar triggers.
- Story: bounded dialogue, choice, registered puzzle and ending graph using shared NarrativeRuntime. Stable node/choice destinations and English/Spanish label IDs required. No executable pack data, dynamic factories, or new account effects.
- Save metadata and v3 runtime checkpoints are owned by the host and shared engine respectively. Prior v2 raw checkpoints with compatible world/labels can migrate; no manufactured quest or skill history.
- Hosted cooperative reference is trusted private LAN, 2–4 seats, synchronized time and resource depletion, private inventory, validated sequence, reconnection. Not a public service or MMO.
- Runtime validation rejects duplicate IDs, unresolved/cyclic prerequisites, impossible NPC cells, mismatched translations and unknown types. Structural JSON schema is only the first gate.

C19 checks the exact public bundle and both bundled mirrors. Do not publish executable code or change existing catalogs.
