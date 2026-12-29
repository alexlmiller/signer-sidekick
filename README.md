# Signer Sidekick

Monitor an existing Stacks PoX-5 signer and manage its pool. Check registration, see who’s in the pool and track rewards against your node and an indexed Stacks API.

![Signer Sidekick dashboard showing signer health and pool activity with sample data](docs/assets/dashboard-overview.jpg)

## Try it with an agent

```text
Read AGENTS.md in https://github.com/alexlmiller/signer-sidekick.
Use the dashboard fixtures to show me what happens on desktop and mobile
when the signer manager is missing. Leave wallets and live signers disconnected.
```

## Try it locally

Use the [pinned Node.js and pnpm versions](docs/operator/development.md#setup). Run these commands from the repo root. Skip the browser download if Playwright already has Chromium.

```sh
pnpm install --frozen-lockfile
pnpm build
pnpm exec playwright install chromium
pnpm test:e2e:dashboard --project=desktop --project=mobile --grep "shows focused recovery"
```

Both checks look for “Signer manager not found” and a **Recheck** button. The test server stops automatically.

## Use

Start with a [running node and signer](docs/operator/node-signer-requirements.md) and a [deployed manager](https://stx.fan/zero_to/signing/). [StacksUp](https://github.com/stx-labs/stacksup) can manage the infrastructure.

[Try Testnet](docs/operator/testnet-deployment.md) or [install on mainnet](docs/operator/deployment.md). Sidekick supports STX-only positions and the STX side of Bitcoin bonds. You can monitor any PoX-5 manager. Each operation needs a [reviewed adapter](docs/operator/deployment.md#manager-compatibility).

Your wallet holds the manager key. Your signer holds the signer key. Optional [reward runs](docs/operator/operations.md#automatic-reward-runs) use a separate low-balance gas wallet and one approved recipe at a time.

[Operations and recovery](docs/operator/operations.md) · [Development](docs/operator/development.md) · [GPL-3.0-only](LICENSE) · [Notices](NOTICE.md) · [Contract sources](contracts/PROVENANCE.md)
