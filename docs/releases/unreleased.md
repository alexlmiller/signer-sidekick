# Unreleased

- Update `@fastify/static` to 10.1.12. It fixes GHSA-7533-p376-8gg5 and GHSA-r799-r9gc-m956, and its glob 14.0.7 / minimatch 11.0.10 dependencies fix GHSA-qxr8-q827-836c and GHSA-g3hv-75wg-m249. Sidekick serves the dashboard with directory listing off, so the listing advisory did not apply to its configuration.
- Raise the `ws` overrides to 7.5.14 and 8.23.1 (GHSA-37g9-w4hg-h9qr) in the unloaded dashboard wallet subtree.
- The Zod 3 exception ([#65](https://github.com/alexlmiller/signer-sidekick/issues/65)) is unchanged: `@reown/appkit-wallet` still depends on Zod 3.22.4.
