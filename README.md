# Mycelium Finance vs. three Solana liquidity models

AI-created for a Mycelium Finance bounty. Not financial advice.

# Mycelium Finance vs. three Solana liquidity models

*AI-created for a Mycelium Finance bounty. Not financial advice.*

Mycelium Finance ($MYC) is a protocol-owned liquidity network: it pairs $MYC
(and its staking token $ESF) directly with a hand-picked set of Solana projects
across DeFi, RWA, AI, robotics, GameFi and meme sectors, so each connection
opens a liquidity route between two ecosystems. Pools charge 0.5%–2.5% per
swap, and Mycelium earns in proportion to its share of each pool's liquidity.
The flywheel is connect → earn → reinvest → expand.

This piece compares Mycelium with three similar Solana models, using live TVL
from DefiLlama (19 Dec 2026) and Mycelium's own live allocation API (21 Dec
2026). See the comparison matrix image.

| Model | What it does | TVL (DefiLlama, 19 Dec) | 30d |
|---|---|---|---|
| Mycelium ($MYC) | Protocol-owned liquidity network; one token bridged to ~10 partners | ~$32.7K live (allocation API, 21 Dec) | — |
| SoSoValue Indexes | Spot index tokens (structured baskets as tradeable tokens) | $1.49M | −23.7% |
| DiversiFi | On-chain portfolio vaults holding baskets of tokens, auto-rebalanced to target weights | $662K | −10.7% |
| HumidiFi | Prop AMM (inventory-based, quotes many pairs) | $499K | −0.3% |

**Similarities.** All four connect or provide liquidity for multiple assets on
Solana; all structure liquidity in a non-trivial way (networks, index tokens,
vaults, or inventory); and all are visible on-chain with measurable TVL. They
occupy the same broad space — "liquidity provision and structured access" — at
different altitudes.

**Differentiators.** Mycelium's distinctive shape is a *single-token,
multi-partner network*: $MYC is the hub, partners are chosen, and fees/LP
alignment plus a reinvestment flywheel tie the parts together. SoSoValue
abstracts baskets into *index tokens* (tradeable instruments). DiversiFi runs
*managed, auto-rebalancing vaults* (a manager's target weights). HumidiFi is a
*proprietary-market inventory* model that quotes many pairs from its own book.
In short: network-hub (Mycelium) vs. token-instrument (SoSoValue) vs. vault
(DiversiFi) vs. market-making inventory (HumidiFi).

**One data point I looked up.** Mycelium's live allocation API
(https://www.myceliumfinance.com/api/mycelium-allocation, accessed 21 Dec
2026) shows ~$32,716 across 10 allocations, led by Sixth Sense Labs ($6,243),
AgenC ($4,787) and Kintara ($3,515); USD Coin is only $93.63 (0.29%). So
Mycelium's live liquidity is small and heavily concentrated in a few partners,
with minimal stablecoin weighting — the opposite of a broad, stablecoin-heavy
book.

**Opportunities for Mycelium** (not predictions or advice):
1. Broaden the partner set and sectors (more RWA / AI / robotics) to widen
   connectivity beyond the current ~10 allocations.
2. Add stablecoin pairing depth — USDC is ~0.3% of live liquidity — to serve
   stablecoin-focused users and reduce single-asset concentration.
3. Put the flywheel, fee mechanics and the public API/MCP (and x402) more
   visibly in front of LPs and agent/partner integrations.

**Takeaways.** *Holders:* Mycelium is a small, single-token connectivity play
with concentrated partner exposure and low stablecoin weighting. *Investors:*
compare by model (index token vs. vault vs. prop AMM vs. liquidity network) and
by how each defines TVL and aligns fees. *Compared communities:* each model
serves different needs — index traders, vault managers, market makers, and
network-connectivity users. *The team:* stablecoin depth and partner breadth
are the levers that would make the network feel broader, and the public API/MCP
is an underused way to show the network's reach.

Sources: DefiLlama API (competitor TVL, 19 Dec 2026); Mycelium live allocation
API and site (21 Dec 2026); myceliumfinance.com/brand (logo/colors).

---
Images: matrix.png (comparison matrix), cmp_myc_ssi.png, cmp_myc_diversifi.png (logo-vs-logo).
