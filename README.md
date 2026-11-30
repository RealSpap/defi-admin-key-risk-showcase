# DeFi Admin-Key Risk Scanner

Which DeFi protocols let one key change or move things? This repository lists single-key admin cases checked by hand on-chain, each with its source, and `python3 scripts/watch_admin_keys.py --out "$(mktemp -d)"` re-reads the cited keys. It is not an audit.

![License: CC BY 4.0](https://img.shields.io/badge/license-CC%20BY%204.0-blue) ![Code: MIT](https://img.shields.io/badge/code-MIT-blue)
![Cases found](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FRealSpap%2Fdefi-admin-key-risk-showcase%2Fmain%2Fbadge-data-cases-found.json&cachebust=20260930)
[![Check a contract: free tool](https://img.shields.io/badge/check%20a%20contract-free%20tool-orange)](https://realspap.github.io/tools/admin-key-checker.html)

**The headline finding:** 30 single-key admin cases (2 Critical, 13 High, 7 Medium, 8 Low) among 108 DeFi protocols and Morpho vault owners checked by hand on-chain. The pattern is the one behind Wasabi Protocol's $5.9M loss in April 2026: admin control held by one key, with no multisig threshold in front of it. Several cases are bounded by a timelock or a guardian, and each row says so.

[Full findings](docs/findings.md) · [All cases at a glance](docs/at-a-glance.md) · [Method and counting rule](docs/method.md) · [Sample authority sheets](authority-sheets) · [Request a check of your protocol](https://x.com/RealSpap)

## Check it yourself

One command re-reads, on the chain, who holds each authority the table in [docs/at-a-glance.md](docs/at-a-glance.md) states: the 31 cases and 78 reads of `watch/cases.json` (the 30 cases of the table, with Clearstar and 3Jane counted once for each chain), on Ethereum mainnet (chain ID 1), Arbitrum One (chain ID 42161), Base (chain ID 8453) and Berachain (chain ID 80094). It needs no key, only public RPC endpoints and the Python standard library, and takes about 40 seconds:

- `python3 scripts/watch_admin_keys.py --out "$(mktemp -d)"`

The date and the chain heads of the last run of the Watch are in `status.json` on the `watch-data` branch, not typed here where they would age. In a fresh folder the script prints these two last lines:

- `Baseline written: 78 checks on 31 cases, 0 unread.`
- `31 case(s), 78 check(s): 0 moved, 0 unread.`

In a fresh folder, as above, the script writes a baseline only if no read contradicts what the registry says the table claims; otherwise it stops with exit code 3. The other exit codes are 0 (every read matched), 1 (a read failed: an RPC error is never counted as unchanged) and 2 (something moved against the previous snapshot, kept on the `watch-data` branch). This shows that the type of each authority (a bare account, a Safe of t of n owners, a timelock delay) and its address are, at those heads, what the table says. It does not show amounts, intentions, or that a key held behind a Safe belongs to one person. The script never asks an endpoint for its chain ID: I asked each endpoint named in `watch/cases.json` on 2026-11-14, and the answer was 1 on all three Ethereum endpoints, 42161 on both Arbitrum endpoints, 8453 on both Base endpoints and 80094 on both Berachain endpoints.

## What is inside

| Where | What |
|---|---|
| [docs/findings.md](docs/findings.md) | The cases, each with its addresses, networks and on-chain reads, then what came back safe and the pattern |
| [docs/method.md](docs/method.md) | The counting rule, the severity scale, what happened to Wasabi, and the method |
| [docs/limits.md](docs/limits.md) | The disclaimer, the caveats and the status of the last research pass |
| [docs/about.md](docs/about.md) | Access to the tool, the sample authority sheets, about, licence |
| [watch/cases.json](watch/cases.json) | The cases the daily Watch re-reads |


## Help

Found a case that moved, or a read that does not match? Open an issue with the chain, the address and the command you ran: see [CONTRIBUTING](.github/CONTRIBUTING.md) and [SECURITY](.github/SECURITY.md).

## Licence

Findings, data, documentation and the sample authority sheets: [CC BY 4.0](LICENSE). Scripts and workflows: [MIT](LICENSE-CODE). Cite with [CITATION.cff](CITATION.cff). Details in [docs/about.md](docs/about.md).
