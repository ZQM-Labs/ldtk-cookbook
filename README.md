# LDtk Cookbook

Practical, testable patterns for building data-driven 2D game levels with [LDtk](https://ldtk.io/), from level structure and entity contracts to export validation and runtime integration.


## Purpose and scope

Practical, testable patterns for building data-driven 2D game levels with LDtk, from level structure and entity contracts to export validation and runtime integration. The current fixture and validator are deliberately narrow and do not establish full editor-export or runtime compatibility.

## Status

**Status:** first contract-tested scaffold. The checked-in JSON is a deliberately minimal LDtk-shaped export fixture, not a claim that a project was opened, saved, or exported by the LDtk editor. Validate real editor exports before relying on the schema in production.

## Prerequisites

- Node.js 20 or newer for the dependency-free validator and tests.
- LDtk editor for validating real project files and exports; the README does not claim the checked-in fixture was opened, saved, or exported by the editor.

## Quickstart

Requirements: Node.js 20 or newer.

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

## Examples / Patterns

- `examples/01-first-level/level-contract.json` — a small level with two stable checkpoint IDs and explicit manual-fallback fields.
- `scripts/validate-level.js` — a dependency-free contract validator for level identifiers, dimensions, checkpoint IDs, and checkpoint bounds.
- `tests/level-contract.test.js` — regression tests for valid input, missing structure, duplicate IDs, out-of-bounds entities, and invalid dimensions.
- `.github/workflows/examples.yml` — Node 20 test workflow.

## Validation

Open a real project in the LDtk editor, export JSON, and run the contract validator against that export before adopting this fixture as a production contract. Editor rendering, world-layout behavior, and game-engine import are not covered by the Node tests.

## Coordinate reference systems and spatial semantics

LDtk level dimensions and entity positions in this example are pixel-space coordinates within a 2D level. They are not geographic coordinates and do not define a CRS/SRID, geodetic axis order, or metre-based distance. A future real-world location-game adapter must document the transform from editor pixels to geographic coordinates separately.

## Data provenance and licensing

The checked-in JSON is a deliberately minimal LDtk-shaped export fixture, not a verified editor export or a real-world venue map. Validate actual editor exports before relying on its schema. Code examples are MIT-licensed unless otherwise stated; individual third-party assets retain their own licenses.

## Data and validation contract

- Level identifiers must be non-empty and unique.
- Pixel dimensions must be positive integers.
- Every `Checkpoint` entity must have a non-empty, unique `checkpoint_id` within its level.
- Checkpoint positions must be finite coordinate pairs and checkpoint rectangles must remain inside the level bounds.
- The validator is intentionally a narrow example contract, not a complete validator for every LDtk version or every layer/entity type.

## Performance and operational limits

The validator checks a narrow example contract: level identifiers, dimensions, checkpoint identifiers, and checkpoint bounds. It is not a complete validator for every LDtk version, layer, or entity type. Tests do not measure editor performance, rendering, world-layout behavior, or game-engine import.

## Security

Treat imported level files, entity fields, asset references, and custom data as untrusted. Validate identifiers, bounds, and referenced assets before loading content. Do not commit secrets, private venue coordinates, or personal/player data into public level fixtures.

## Relationships

The planned engine-adapter examples target [Godot Cookbook](https://github.com/ZQM-Labs/godot-cookbook) and [Phaser Cookbook](https://github.com/ZQM-Labs/phaser-cookbook). No runtime importer or verified editor-to-engine integration is established by the current fixture.

## Maintenance

The current implementation is a contract-tested scaffold using Node.js 20. A pinned-version LDtk editor export fixture, schema-drift checks, richer entity/reference validation, and engine adapters remain planned. Revalidate against actual editor exports before broadening the contract.

## Roadmap

1. Typed gameplay fields and required-field validation.
2. Entity references and missing-target detection.
3. A pinned-version LDtk export fixture and schema-drift check.
4. Engine adapter examples for Godot and Phaser.
5. Asset/reference checks and a release validation report.

## Contributing

- [ ] Example includes purpose, input format, and expected output.
- [ ] Identifiers and entity fields are documented.
- [ ] Invalid input has a regression test.
- [ ] `npm test` passes locally and in CI.
- [ ] Editor/runtime verification status is stated accurately.
- [ ] README and example status agree.

## License

Unless otherwise stated, code examples are MIT-licensed. Individual third-party assets retain their own licenses.


## ZQM maintainer workflow

ZQM maintainers and authorized agents must complete an institutional-governance pre-flight before every work unit and a post-flight after every outcome, including research, planning, audits, implementation, no-change, blocked, and deferred work. If required context is unavailable, affected work is blocked. The private institutional source is intentionally not linked from this public repository. Preserve the published contribution guidance; material changes use branches and pull requests. This notice does not authorize merges or deployments.
