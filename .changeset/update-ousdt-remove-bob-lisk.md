---
'@hyperlane-xyz/registry': patch
---

The bob, lisk, and tea chains were removed from the oUSDT production and staging warp route deploy and config files. The Chainlink CCIP token pools were also removed from the extraBridges list in the production deploy config on ethereum, celo, optimism, base, and zerogravity, revoking their xERC20 mint and burn permissions. The production fee-contract owners on ethereum, celo, bsc, and arbitrum were rotated to the shared Turnkey warp-fees owner (tron keeps its WarpFees ICA).
