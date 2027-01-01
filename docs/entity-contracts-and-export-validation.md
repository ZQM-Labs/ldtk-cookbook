# Entity contracts and export validation

A level editor earns its keep when gameplay code can trust the data it
exports. That trust does not come from the editor's interface; it comes from a
contract — the set of promises about identifiers, fields, bounds, and
references that every exported level keeps — and from automated checks that
fail the build when a level breaks those promises. This guide explains the
contract this cookbook's validator enforces, why each rule exists, where the
contract deliberately stops, and how to grow it without fooling yourself about
what has been verified. The current fixture is a minimal LDtk-shaped export,
not a verified editor export, so everything here should be revalidated
against real exports from your installed LDtk version before production use.

## Identifiers are API

The validator requires level identifiers to be non-empty and unique, and every
`Checkpoint` entity to carry a non-empty `checkpoint_id` that is unique within
its level. These rules exist because identifiers are how everything else
refers to content: save files record which checkpoint a player reached, quest
logic names the level it expects, analytics aggregate by identifier, and bug
reports quote them. A duplicated checkpoint identifier does not produce an
error at authoring time; it produces a player respawning at the wrong place
weeks later. Treat identifiers as a public API once content ships — renaming
one is a breaking change for saves and references, so choose stable,
descriptive names at authoring time and let display text change freely around
them. The fixture's `start` and `finish` values are the right shape: short,
lowercase, and meaningful without depending on position.

Note the scope of the uniqueness rule: checkpoint identifiers must be unique
within a level, not across the whole project. If your game needs globally
unique checkpoint references — for cross-level quests or server-side progress
tracking — that is a stronger contract than this validator enforces, and it
should be added as an explicit check rather than assumed.

## Bounds, dimensions, and coordinate meaning

Pixel dimensions must be positive integers, checkpoint positions must be
finite coordinate pairs, and each checkpoint rectangle must lie entirely
inside its level's pixel bounds. Bounds checking catches a whole family of
authoring accidents: entities dragged outside a resized level, levels shrunk
after content was placed, and copy-pasted entities carrying coordinates from a
larger map. An out-of-bounds checkpoint may render nowhere, collide with
nothing, and still exist in the data, which is the worst kind of defect —
invisible in play, present in logic.

Coordinates in this contract are pixel-space positions inside a 2D level, with
the grid size recorded per layer (16 pixels in the fixture). They are not
geographic coordinates and define no map projection, axis order, or
metre-based distance. If a location game later maps level positions onto real
places, that transform — origin, scale, orientation, and precision — is a
separate documented contract, and tile or pixel indices must never be treated
as latitude and longitude by implication.

## Typed fields and explicit fallback metadata

Each checkpoint in the fixture carries two fields: the string
`checkpoint_id` and the boolean `manual_fallback_allowed`. The boolean is the
more instructive of the two. It records, in data, whether a player who cannot
reach or trigger the checkpoint normally may be offered a manual alternative.
Making that an explicit per-entity field — rather than a global assumption or
a naming convention — means design intent is reviewable in the export, testable
by the validator, and changeable per checkpoint without code changes. The
general principle transfers to any entity type: fields that affect gameplay,
accessibility, or rewards belong in typed entity definitions with deliberate
values, not in free-text notes or layer names.

The same explicitness applies to trust. Checkpoint metadata describes authored
content; it is not proof that a player arrived anywhere, and it must never be
treated as authorization for paid content, prizes, or durable scores. A game
client can be modified to claim any checkpoint, so protected rewards and
progress decisions belong on a server that validates the claim independently.

## Where the contract stops

The validator is intentionally narrow. It checks level identifiers,
dimensions, checkpoint identifiers, field-instance structure, and checkpoint
bounds. It does not validate other entity types, tile layers, tileset
references, entity references to other entities, required-field completeness
beyond `checkpoint_id`, world layout between levels, or whether referenced
asset files exist. It is not a complete validator for every LDtk version, and
schema drift between editor versions is a real risk: a field renamed or
restructured by an editor upgrade can pass silently if no check covers it.
Pinning a real editor export as a regression fixture and diffing its structure
on editor upgrades is the standard defense, and it remains future work for
this repository rather than a property it already has.

Grow the contract in the order failures would hurt: entity references and
missing-target detection first, because dangling references crash importers;
typed required fields next, because missing values become runtime defaults
nobody chose; asset existence checks after that, because a missing tileset
usually fails loudly. Each new rule needs a regression test with invalid input,
following the existing suite's pattern of testing valid data, missing
structure, duplicates, out-of-bounds entities, and invalid dimensions.

## Provenance, licensing, and release checks

Level data is content, and content needs provenance. Record where tilesets and
entity art came from, their licenses and attribution requirements, and any
modifications, at import time. The fixture in this repository is synthetic and
contains no real venue or location data; real projects must keep private
coordinates, personal data, and secrets out of public level files, and treat
imported level files, entity fields, and asset references as untrusted input
to validate before loading.

Before a level set ships, run the validator in continuous integration on every
export, open the exported data back in the editor to confirm it round-trips,
and import it into the target runtime to check rendering, collision, and
entity behavior in play. The Node.js tests in this repository cover only the
first of those gates. Naming which gates a given export has actually passed —
validator, editor, runtime — is what keeps a green checkmark from overstating
the evidence.
