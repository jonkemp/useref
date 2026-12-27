# AGENTS.md

## Parser contract

This is the CommonJS HTML parser used by gulp-useref. Keep stream handling in the consumer. The public function in `index.js` returns a two-element array with transformed HTML first and the replacement map second.

Follow the processing order when tracking a bug. `lib/getBlocks.js` finds build blocks, `lib/transformReferences.js` rewrites the HTML, and `lib/compactContent.js` assembles the map. For a parser fix, add a regression in `test/test.js` with input in `test/testfiles/` where useful. Check both outputs, including asset order.

## Verification

Use a current CI runtime (Node 22, 24 or 26) for development. The package's older engine floor does not describe the lint toolchain.

- Install with `npm ci --ignore-scripts`.
- Run `npm run lint` for the entry point and library, then `npm test` for Mocha.
- Review `CONTRIBUTING.md` before submitting changes. Target this fork's `master` branch for local maintenance.
- Use `npm run coverage:gate` for the Mocha suite with coverage enforcement. Run `npm run test:coverage-gate` when changing the policy. Keep the `index.js` and `lib/**/*.js` inventory aligned with the published parser. See [Coverage](README.md#coverage).
