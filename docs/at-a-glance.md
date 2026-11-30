# Cases at a glance

The table that used to open the README: one row per published case, with the amount under the key. The evidence for each row is in [findings.md](findings.md); the counting rule and the severity scale are in [method.md](method.md).

| Protocol | Defect type | Amount under the key | Severity |
|---|---|---|---|
| Aurus (TXAU/TXAG/TXPT) | Bare EOA | ~$900K (real market cap) | High |
| cVault Finance / CORE | Bare EOA | $3.84M+ | Critical |
| Smilee Finance / gBERA | AccessControl, 4 holders but only 2 effective keys, no threshold | ~$1.05M (was ~$750K at the first check, WBERA price up) | High |
| DELTA LSW (cVault legacy) | Bare EOA, behind a modifier named `onlyMultisig` and a contract that are not a multisig (details in `docs/findings.md`) | ~$36K | Medium |
| Fake World Assets / FWA | Bare EOA | No dollar figure (risk is future proceeds routing, not funds already parked; the contract itself holds ~$160) | Critical |
| TokenWorks NFT Strategies (same key as FWA) | Bare EOA | No dollar figure (fee routing and transfer gating; the ~22 ETH and 37 CryptoPunks treasury is walled off by a restricted final-owner contract) | Medium |
| UwU Lend | Bare EOA | $48,000 to $62,000 | High |
| JayPeggers | Bare EOA | ~$188,460 | Medium |
| APY Finance | 1-of-N Safe | ~$51,300 (of which ~$18,500 sits directly in the Safe) | High |
| DeFIL | Bare EOA, dormant | No dollar figure | Low |
| ChickenSwap | Bare EOA, dormant | ~$150.57 (pool liquidity) | Low |
| MiniSwap | Bare EOA, dormant | ~$277.41 (pool liquidity) | Low |
| Mars Poolin | Bare EOA, dormant | ~$0.10 (pool liquidity) | Low |
| Sentora (Morpho PYUSD and RLUSD vaults) | 1-of-1 Safe (owner and curator) | ~$743M deposited in the two vaults on 2026-11-14, not directly drainable (3-day timelock, withdrawals cannot be gated) | Medium |
| UltraYield (Morpho vaults) | 1-of-N Safe (1 of 5) | ~$240K | Medium |
| K3 Capital (Morpho vault) | 1-of-N Safe (1 of 3) | ~$0 (empty vault) | Low |
| frobUSDC (Morpho vault, Arbitrum) | 1-of-1 Safe | ~$1.1M deposited, not instantly drainable (24-hour timelock, live guardian) | Medium |
| Duplicated Key (Morpho vault) | Bare EOA, also its own guardian and curator, zero timelock | ~$1.26M of third-party assets, currently frozen at 100% market utilisation | Medium |
| 1337 USDC (Morpho vault) | Bare EOA, zero timelock, no guardian, no curator | No dollar figure (the vault's stated $175.7M is accrued interest on a frozen sdeUSD claim, see below) | Low |
| Not Gauntlet (Morpho vault, Arbitrum) | Bare EOA, zero timelock, no guardian | No dollar figure (owner holds 99.73% of the shares, and the position is frozen) | Low |
| Clearstar and 3Jane (15 Morpho vaults, 2 chains) | Bare EOA owner on Ethereum and Base at once | ~$6.3M stated, bounded by a 72-hour timelock and a separate guardian on every vault | Low |
| Reservoir rUSD / srUSD | Bare EOA, sole admin, can grant itself minting | ~$852K on Ethereum (rUSD ~$230K, srUSD ~$622K), protocol TVL $72.1M across chains | High |
| OpenEden USDO | Bare EOA on upgrade, admin and mint (regulated RWA issuer, where direct issuer control is often by design) | ~$14.0M to $14.3M | High |
| Agora AUSD | Bare EOA owns the proxy admin (upgrade), no timelock (fiat-backed issuer, where direct issuer control is often by design) | ~$77.2M | High |
| Socket Gateway | Bare EOA, sole owner, adds and removes the routes that run against users' token approvals | No dollar figure (exposure is users' outstanding approvals, not funds held by the contract) | High |
| Kraken kBTC | Bare EOA owns the token and its upgrade (regulated custodian, issuer control by design) | ~$573M | High |
| Coinbase cbETH | Bare EOA upgrade key, never used on-chain; owner and minter admin are also bare EOAs (regulated issuer) | ~$1.20B | High |
| Coinbase cbBTC | Bare EOA upgrade key, never used on-chain; owner and minter admin are also bare EOAs (regulated issuer) | ~$3.84B | High |
| Binance wBETH | Two bare EOAs: one upgrades the token, the other is owner, minter admin, pauser and blacklister at once (exchange issuer) | ~$9.4B | High |
| StakeStone STONE | Bare EOA owns the token's bridge trust settings (an indirect mint path) and the vault's fee and strategy cleanup, no timelock | ~$21.2M (Ethereum supply) | High |

By severity: 2 Critical, 13 High, 7 Medium, 8 Low, across the 30 cases above. cVault Finance/CORE and Fake World Assets currently share the top spot: both Critical, both with documented hostile activity around the key (phishing-tagged incoming transfers), not only a weak setup.
