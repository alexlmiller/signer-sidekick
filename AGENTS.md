# signer-sidekick

## Set up and run

Use the [development toolchain](docs/operator/development.md#setup). Run `pnpm install --frozen-lockfile`, `pnpm build`, then `pnpm --filter @stx-labs/signer-sidekick cli help`. Check the command list. For the dashboard, `pnpm test:e2e:dashboard` uses installed Chromium and starts and stops its own fixture server. No signer or wallet is needed.

## Development

Follow [development checks](docs/operator/development.md) for the affected package. Use fixtures for signing and dashboard tests.
