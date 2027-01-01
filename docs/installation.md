# Installation and first verification

This guide sets up the two tools this cookbook uses: the LDtk editor for
authoring levels and exporting real project data, and Node.js 20 or newer for
the dependency-free contract validator and its tests. One distinction matters
before anything is installed: the checked-in JSON fixture in this repository
is a deliberately minimal LDtk-shaped export, not a file that was opened,
saved, or exported by the LDtk editor. The setup below therefore has two
halves — verify the validator against the fixture, then verify the fixture's
assumptions against a real editor export of your own.

## Install the LDtk editor

Download LDtk from the official site (<https://ldtk.io/>) and choose the build
for your operating system. LDtk is a level editor for 2D games built around
typed entity definitions, layered levels, and JSON export, which is exactly
the shape this cookbook's contract checks. Install it, launch it once, and
confirm it opens without error. Record the exact editor version in your
project notes: LDtk's JSON format evolves between releases, the fixture in
this repository carries a `jsonVersion` field of 1.5.3 as part of its shape,
and neither that field nor this guide is a claim about which editor version
produced or validated the fixture. When you export from your installed
version, its `jsonVersion` value is one of the first things to compare.

LDtk itself is free and open-source, but that license covers the editor, not
your level content, tilesets, or entity art. Tilesets and other imported
assets keep their own licenses, and recording their provenance is part of the
workflow the companion guide in this cookbook describes.

## Install Node.js

The validator and tests need Node.js 20 or newer and no third-party packages;
`package.json` declares that engine requirement and a single test script.
Check what you have before installing anything:

```sh
node --version
```

If the command is missing or reports an older major version, install a current
Node.js release from <https://nodejs.org/> or your operating system's package
manager, then re-run the check in a fresh terminal. No `npm install` step is
needed for this repository because there are no dependencies to fetch, which
also means the test run works offline and cannot be broken by a registry
outage.

## Verify the validator against the fixture

From the repository root, run the test suite and then the validator directly
against the checked-in fixture:

```sh
npm test
node - <<'NODE'
const fs = require('node:fs');
const { validateLevelExport } = require('./scripts/validate-level');
const data = JSON.parse(fs.readFileSync('examples/01-first-level/level-contract.json', 'utf8'));
const errors = validateLevelExport(data);
if (errors.length) {
  console.error(errors.join('\n'));
  process.exit(1);
}
console.log('Level contract valid');
NODE
```

The fixture describes one level, `Village`, at 256×192 pixels, with an
`Entities` layer holding two `Checkpoint` entities whose `checkpoint_id`
fields are `start` and `finish`. The validator checks that level identifiers
are non-empty and unique, pixel dimensions are positive integers, checkpoint
identifiers are non-empty and unique within their level, and checkpoint
rectangles stay inside the level bounds. The regression tests cover valid
input plus missing structure, duplicate identifiers, out-of-bounds entities,
and invalid dimensions. A green run proves the validator enforces that narrow
contract on data shaped like the fixture — nothing more.

## Verify against a real editor export

Now close the gap the fixture leaves open. Create a small project in your
installed LDtk editor: one level, an entity layer, and a `Checkpoint` entity
type with a string field named `checkpoint_id` and a boolean field named
`manual_fallback_allowed`, matching the fixture's field names. Place two
checkpoints, export the project JSON, and run the same validator command
against your exported file. Differences between your export and the fixture —
field ordering, additional properties, how entity instances reference their
definitions, the `jsonVersion` value — are expected, and each one is
information about where the narrow contract ends and real LDtk output begins.
If the validator rejects a legitimate export, that is a finding about the
validator's scope to record and fix deliberately, not a reason to hand-edit
the export until it passes.

Keep the editor project file, the exported JSON, and any tileset assets as
separate artifacts with separate roles: the project is the editable source,
the export is a regenerable build input, and hand-editing exports breaks the
next regeneration.

## What this setup does not prove

Passing tests do not prove editor rendering, world-layout behavior, tileset
handling, or game-engine import, and continuous integration for this
repository runs only the Node.js tests — it does not launch the LDtk editor.
Treat a real export checked by the validator, opened again in the editor, and
imported into the target runtime as three separate gates, and record the
editor version and export settings used at each one.
