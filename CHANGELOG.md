# Changelog

All notable changes to `glassnode-terminal` are documented here. The project follows
[semver](https://semver.org/); see [CONTRIBUTING.md](./CONTRIBUTING.md) for how versions and this
file are updated.

## 0.2.5

- Update Ink to 8.0.0 (React 19.3+, already required). The terminal size is now read defensively
  because Ink 8 types `stdout` as a generic stream; behaviour is unchanged.
- Security: require `ws` 8.23.0 or later (high-severity advisory in earlier 8.x releases) and
  raise the bundled `zod` to 4.6.6+ (out-of-memory denial of service, GHSA-mrhx-c7xc-m3w5).
- Update `@x402/evm` and `@x402/fetch` to 2.33.0 and `viem` to 2.58.10, plus minor and patch
  updates of development dependencies.
- Development dependencies only (not installed with the package): raise `vite` (8.1.7+) and
  `source-map-js` (1.2.2+) for their security advisories, and bump the pinned GitHub Actions
  (`actions/setup-node` 7.1.0, `pnpm/action-setup` 6.1.1).

## 0.2.4

- Add repository owners in `CODEOWNERS` so GitHub can request ownership reviews automatically.

## 0.2.3

- Keep successful metric data visible when the optional price overlay fails, and show an overlay
  warning. Toggling the overlay no longer refetches the primary metric, avoiding extra x402 calls.
- Ignore obsolete metric/overlay responses and reset data, loading and errors when selection is
  cleared.
- Show missing chart values and price timestamps as gaps instead of zeros. Structured responses
  offer table mode rather than displaying a fabricated chart.
- Selecting an item in the middle pane commits the highlighted metric/asset pair in both browse
  modes, including when entering that pane with Tab.

## 0.2.2

- The repository moves to [glassnode/glassnode-terminal](https://github.com/glassnode/glassnode-terminal)
  (from planadecu/glassnode-terminal; GitHub redirects the old URLs). `repository`, `bugs`,
  `homepage` and the README links point there.
- `LICENSE` and `NOTICE` name Glassnode AG as a copyright holder alongside the original author, and
  `package.json` lists Glassnode AG under `contributors`. The license stays Apache-2.0.
- Releases now follow the same flow as
  [glassnode-api](https://github.com/glassnode/glassnode-api-ts-client): every PR bumps `version`
  and adds an entry here, and a merge to `main` publishes that version to npm after a maintainer
  approves it (npm Trusted Publishing with provenance), then tags it and creates the GitHub Release
  from this file. Pushing a `v*` tag no longer publishes.
- CI checks that the top heading of this file is `## <package.json version>`, and every GitHub
  Action is pinned by commit SHA.
- Adds `CONTRIBUTING.md` and this changelog.
- PR CI requires a version greater than the base commit and nonempty release notes. PRs into
  `release/**` retain the exception for preparing a release without intermediate version bumps.

## 0.2.0

- **x402 pay-per-call mode**, with a metric catalog bundled into the package so a wallet-only user
  can browse without paying for metadata calls.
- **glassnode-api 1.0.0.** Startup now loads all metric metadata despite the API's rate limit (it
  waits for the limit window instead of dropping about 16% of it), and point-in-time metric variants
  no longer leak into the metric list.
- **Charts**: colored axes, draw order, thinner lines. In VS Code, iTerm2 and kitty the chart stays
  on screen and fits its pane (ink-uplot 0.2.16).
- The table view fits its pane, and the selected row stays visible when the pane gets shorter.
- Requires **Node.js >= 22** (was >= 18).
- Relicensed from MIT to **Apache-2.0**; adds `NOTICE`. Earlier versions stay MIT.

## 0.1.2

- Fixes `npx glassnode-terminal` exiting silently on machines without the dev toolchain.

## 0.1.1

- README: `npx` quick start.

## 0.1.0

- First release: a three-pane TUI (assets, metrics, data) for Glassnode on-chain and market data,
  with search, a chart and table view, a price overlay, a live price ticker and a log view.
