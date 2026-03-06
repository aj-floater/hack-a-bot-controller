# v2.0 Release Assets

Use this directory to store manufacturing outputs for board revision 2.0.

## Expected contents
- `gerbers/`: Gerber and drill outputs.
- `bom/`: Bill of materials exports.
- `pick-and-place/`: Position files for assembly.

## Suggested flow
1. Run ERC/DRC in KiCad and resolve issues.
2. Export release artifacts into the folders above.
3. Commit artifacts with a matching changelog update in `HARDWARE_CHANGELOG.md`.
4. Tag release candidate and production tags (for example `v2.0-rc1`, then `v2.0`).
