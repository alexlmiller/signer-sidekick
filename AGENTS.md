# Signer Sidekick

## Set up and run

Use the [pinned toolchain](docs/operator/development.md#setup). Run the [local dashboard check](README.md#try-it-locally) from the repo root. For the missing manager case, report what the [fixture test](test/e2e/dashboard/dashboard.spec.mts) verifies on each viewport. Playwright starts and stops its own local server.

After building, run `pnpm --filter @stx-labs/signer-sidekick cli help` to list commands. Keep trials on fixtures. Never use real keys or connect a wallet, signer or live node for a demo.

## Development

Read the [product scope and decisions](docs/product/scope-and-decisions.md) and [dashboard design](design/README.md) before product changes.

For dashboard changes run the full `pnpm test:e2e:dashboard` suite. Follow the [checks for the affected package](docs/operator/development.md). Keep display caches separate from signing decisions. Run the full checks before changing an adapter or authority boundary.
