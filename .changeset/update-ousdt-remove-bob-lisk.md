---
'@hyperlane-xyz/registry': patch
---

The bob, lisk, and tea chains were removed from the oUSDT production and staging warp route deploy and config files. The Chainlink CCIP token-pool bridges were also removed as allowed xERC20 minters on ethereum, celo, optimism, base, and zerogravity in the production deploy config. The production fee-contract owners on ethereum, celo, bsc, and arbitrum were rotated to the shared Turnkey warp-fees owner (tron keeps its WarpFees ICA).
