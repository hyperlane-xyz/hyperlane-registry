# @hyperlane-xyz/registry

## 26.4.0

### Minor Changes

- c2eb84d: added staging and prod deploy configs for the Aevo USDC and WETH warp routes
- 84a4c50: added Aevo mainnet metadata and Hyperlane core deployment addresses
- e8ce71d: Add Aleo synthetic warp route core and deploy configs for HYPE, NVDAx, PAXG, QQQx, SPYx, and TSLAx. Include all six routes in the Nexus allowlist.
- ef7a664: added Collect mainnet metadata and Hyperlane core and ICA deployment addresses
- 774cf8f: extended USDC/eclipsemainnet to Elysium with bridged USDC collateral, Fast Path validation, and reciprocal EVM routing fees; included EVM-to-Solana quoted fees and preserved the Eclipse synthetic mint
- f1292c8: Add the JitoSOL Aleo–Solana warp route configs.
- 632b889: Add the existing heyAura ADX collateral route between BNB Chain and Ethereum, with its deployed security settings.
- ba42a3e: Updated Hyperlane dependencies to SDK 46.0.0 and Utils 46.0.0, which add the `EvmHypAevoXERC20` token standard and Aevo xERC20 limits to the warp route schema, and `zod` to 4.6.7 to match them.

### Patch Changes

- e290ba0: added tea.drpc.org as a fallback rpc for the tea chain so agents have a healthy endpoint when rpc.tea.xyz is unreachable
- cc81b51: Use official Aleo icons with consistent padding for chain and asset logos.
- aa7cc3d: updated default ISM deployment addresses for Aevo 3-of-4 and Elysium 2-of-3 validator enrollment
- 05d6720: Add missing logo URLs and CoinGecko IDs to the HYPE, PAXG, QQQx, SPYx, and TSLAx Aleo routes.
- d6cf568: Remove custom ISMs from Aleo testnet warp routes and update their Sepolia deployment metadata.
- 9925c20: updated EVM default ISM addresses for the Collect, Arc, and Robinhood validator enrollments
- be8c92e: Added message 0x6d7e1ad48083415d0fbcebb2dd82e3ba8a933af1b742837cc31255900153f30c to the mainnet relayer denylist.
- cc616d3: A permanently-undeliverable ICA v2 reveal message (0xc01b5724cd64103ca7e70246575560fde94a345fb5c345cce8001d366364ea78) to ethereum was added to the mainnet relayer runtime denylist. Its process() call reverts, so the Lander built an un-includable transaction whose escalated max fee exceeded the relayer signer's balance, freezing the ethereum signer's nonce and stalling all mainnet3 ethereum relaying.
- 26632df: A mainnet relayer denylist rule was added that blocks all outbound radix messages during the Weft V2 exploit response.
- 79f4fbc: Three permanently-undeliverable messages to ethereum were added to the mainnet relayer runtime denylist. Two ICA reveals (0xe08ac94245e6044c36de5870551ca786aa71ac1600dd776ccb078f019cf6d451, 0xd43e37656755df02a35407e8cca6b38055affffba6b1044639184fced5c33bfc) revert with InsufficientBalance for USDC because the interchain account no longer holds the USDC it must send (swept), and one USDC transfer (0xcd80187aad80778fdc5fd13680f1512aa68ddbe9de155f350b794f4403a2bd64) reverts with "Blacklistable: account is blacklisted" from Circle's USDC blacklist.
- 6ab090d: added a relayer denylist rule for a permanently-undeliverable USDC/radix message (radix->ethereum) whose withdrawal recipient is on Circle's USDC blacklist.
- 2e989a9: Marked Abstract, Metis and Mocachain as deprecated.
- 2edc30e: Marked KYVE as deprecated.
- 8d0aa6a: marked lazai as deprecated
- b4b655f: marked bob, mantra, legacy nesa, nexus, somnia, and tea as deprecated
- 4a26360: Updated Eden's default RPC to https://rpc.eden.zone.
- 6169033: limited the Collect agent indexing chunk to 999 for compatibility with the public RPC log range limit
- b105995: The KII/kiichain rate-limited ISM maxCapacity on bsc was synced down to the on-chain value of 250K KII/day, where the owner lowered it from the previously-recorded 10M.
- 68587d5: The KII/kiichain rate-limited ISM maxCapacity on bsc was set to 2M KII/day, matching the owner Safe transaction that lowers the temporary 8.8M increase.
- 2e2b62c: The KII/kiichain rate-limited ISM maxCapacity on bsc was synced up to the on-chain value of 1M KII/day, where the Kiichain team raised it from the previously-recorded 250K.
- 44533d1: The KII/kiichain rate-limited ISM maxCapacity was synced up to the on-chain value of 250K KII/day on all six legs (base, bsc, ethereum, kiichain, mantle, polygon), where the owner had raised it from the previously-recorded 10K.
- be3e3c4: Updated the ETH, KROWN, USDC and USDT warp route owners on Krown and the ETH and USDC router and blacklist ISM owners on Base to match the on-chain Safes.
- c849713: Added Multicall3 batchContractAddress for citrea and nesachain, and fixed the citrea block explorer apiUrl.
- e24b8fa: Added Multicall3 batchContractAddress for igra.
- b252e7c: Updated Igra's gas price feed to use the active CoinGecko ID for wrapped iKAS.
- 857899a: removed mantle from the KII/kiichain warp route after it was unenrolled on-chain, and synced the bsc rate-limited ISM maxCapacity to its on-chain value
- f00b56f: the NES/bsc nesa route was removed from the Nexus warp route allowlist
- 2a74d7b: restored MANTRA availability
- da2eb76: Updated MoonPay USDC and USDT to use the Fastpath ISMs with the new Abacus Works validator and added Eclipse USDC rebalancing permissions between Arc and BSC.
- 30b8c65: Sync ADX/bsc-ethereum owners with on-chain state.
- 135199f: synced the KII/kiichain rate-limited ISM maxCapacity on all six legs (base, bsc, ethereum, kiichain, mantle, polygon) down to the on-chain value of 10,000 KII to resolve warp config drift
- 92e4e15: The ETH, USDC, USDT and KROWN krown warp route deploy configs were synced to the paused PausableHook that the Krown owner Safes set on every router leg.
- bbcd25d: The Ethereum/Turkchain ETH warp route was added.
- dd6b77c: The mainnet relayer denylist rule blocking all outbound radix messages, added during the Weft V2 exploit response, was removed.
- 5ea105d: raised ApeChain’s reorg period from 5 to 90 blocks to give agents more time to confirm chain history
- 2558993: updated ETH/viction native-chain fees to offchain-quoted linear fees with a 30bps fallback
- 960d346: the FUEL/base-bsc-ethereum deploy config was synced to on-chain state: the base synthetic router owner was updated to the customer's rotated 4/7 Safe (0x783DE17C...), and the base proxyAdmin owner was pinned to its unchanged 1/1 Safe (0x19698d3267...).
- 761037f: the KII/kiichain rate-limited ISM maxCapacity was synced down to the on-chain 10K value on base, ethereum, kiichain, mantle, and polygon; bsc stays at its on-chain 1M value.
- c804832: The KII/kiichain rate-limited ISM maxCapacity was synced up to the on-chain 250K value on base, ethereum, kiichain, mantle, and polygon; bsc stays at its on-chain 1M value.
- 5e37805: The MITO/mitosis bsc fallback routing ISM owner was updated to the Mitosis governance Safe to match on-chain state.
- f71b7ff: The bob, lisk, and tea chains were removed from the oUSDT production and staging warp route deploy and config files. The Chainlink CCIP token pools were also removed from the extraBridges list in the production deploy config on ethereum, celo, optimism, base, and zerogravity, revoking their xERC20 mint and burn permissions. The production fee-contract owners on ethereum, celo, bsc, and arbitrum were rotated to the shared Turnkey warp-fees owner (tron keeps its WarpFees ICA).
- a06c197: updated the radix owner of the WBTC/ethereum-radix and XRD/radix warp routes to the rotated Radix owner account.
- 52f0787: Update Turkchain Mainnet (Chain ID 1919, Domain ID 1919) Hyperlane Core deployment addresses to the newly deployed contracts.

  Register the new Interchain Gas Paymaster (IGP) at `0xe6FD7030A10CDA22eD8Ea7802e5f30e9e0Eb9894`.

  This update replaces the previous Turkchain Mailbox address and is a breaking change for integrations referencing the earlier deployment. Existing messages and contract state are not automatically migrated.

  Current validators and relayer use this deployment; historical ETH message delivery is confirmed in both directions. This does not certify public readiness, gas oracle configuration, or migration of legacy applications.

  Deployment provenance:

  - Turkchain Mainnet Mailbox creation transaction: https://turkscan.com/tx/0xa18fd0730c137a4bd3362dfb7d650ef35d456f68f7932a0ba46145afb421f950
  - Deployed Mailbox: 0x5a1a042619AAE32c5282dB94769f78DF93AEeE6d

  Read-only provenance recheck: Mailbox localDomain=1919, deployed bytecode and linked contracts at Turkchain block 3103698 (`0x0de565200c8d8817b0fb94098d6f184f434f9900d5507443ec00ff5a703dd68a`). Ethereum→Turkchain delivery transaction: https://turkscan.com/tx/0x363ffd72a933807eb373f1ad7fb5a575ee083835444f1b3cef798a26d09029a7. The existing quotedCalls utility is retained; no deployment is performed by this Registry change.

- 7ab70dd: CCTP v2 standard and fast rebalancing bridges were added to the USDC/mantra warp route deploy config, and the arbitrum, base and mantra owners were moved to ICAs controlled by the ethereum Safe. CCTP v1 bridges were kept.
- ed1c2e6: CCTP v2 standard and fast rebalancing bridges were added to the USDC/pulsechain warp route deploy config. CCTP v1 bridges were kept. All non-ethereum owners were moved to ICAs controlled by the team Safe on ethereum.

## 26.3.0

### Minor Changes

- a03afaa: added Elysium mainnet metadata and Hyperlane core deployment addresses
- 70cb793: A mainnet relayer denylist was added at `deployments/relayer/mainnet-denylist.json`, seeded from the monorepo's static relayer blacklists, with a unit test enforcing the relayer's rule schema.
- 6a04d58: Extended the IKAS/igra warp route with a Robinhood synthetic iKAS leg and recorded Igra's existing composed hook.

  Added the IGRA/igra deployment configuration for collateral IGRA on Igra and synthetic IGRA on Robinhood, along with the official IGRA token logo and Nexus allowlist entry.

- 6c634a5: A separate testnet relayer runtime denylist was added, preserving the nine testnet match rules and seven shared exploit-address entries from the monorepo. Both environment feeds were covered by schema, domain, and duplicate validation.

### Patch Changes

- 8fe9e0f: Added the USDG/aleo warp route to the Nexus universal router allowlist.
- fd1acc2: Added the ZEC/aleo warp route to the Nexus universal router allowlist.
- e45a9e3: The Arc block explorer family was set to other because the explorer.arc.io API sits behind a Cloudflare challenge, which made contract verification checks return errors.
- e45a9e3: added monad CCTP v2 standard rebalancing bridges and the rebalancer to the USDC/eclipsemainnet deploy config
- e8246a3: updated EVM core ISM addresses for Elysium enrollment with the Abacus Works and Luganodes 2-of-2 validator set
- c02f061: The Arc block explorer was switched from the unresolvable arcscan.app to the official Blockscout explorer at explorer.arc.io.
- 9a77902: removed Katana's fixed transaction fee overrides so fee estimates follow network conditions.
- 41cbe81: preserved whole-body matching for the seven migrated exploit addresses in both relayer denylist feeds
- d350acb: MAGIC/abstract base expected config was synced after the base owner re-enrolled ronin and transferred ownership to a Safe.
- 98b0a34: MAGIC/abstract base expected config was synced after the base owner unenrolled ronin
- cb50e2e: migrated the Aleo USDT route and peer connections to the v3 ARC-22 router and updated its deployment configuration
- d60d213: The NES/bsc nesachain deploy config was updated with the owner-applied 2M NES/day rate-limited hook and ISM.
- 4251adb: Aleo warp routes on Nexus were re-enabled by removing the temporary disabled notice.
- 53094a4: relayer denylist `bodyRegex` patterns were restricted to regex syntax that the rebalancer reads like the relayer
- 853a5e6: updated core ISM deployment addresses and Tempo's active ISM component aliases for the governance rollout
- 05582ad: configured the native ETH/viction legs to accept Ethereum-, Base-, and Arbitrum-origin fastpath validation with the current 2-of-3 validator set and standard-validation fallback; retained mailbox-default validation on Viction
- 243ce55: updated Tempo's default and routing ISMs, deployed its current aggregation hook factory and hook, and registered its V3 ICA router and QuotedCalls
- 7e8ac68: extended USDC/eclipsemainnet Fast Path validation to Base and Arbitrum origins on EVM destinations, retaining mailbox validation as a fallback and excluding Eclipse and Solana destinations
- 7304d00: CCTP v2 standard and fast rebalancing bridges were added to the USDC/electroneum warp route deploy config. CCTP v1 bridges were kept. The avalanche and base owners were moved to ICAs controlled by the Electroneum team Safe on ethereum.
- 2e4b876: viction reorgPeriod was raised from 15 to 90 after a 25-block reorg
- 7cba3b8: The USDC/radix Ethereum leg pausableIsm was set to unpaused.

## 26.2.0

### Minor Changes

- fb0521f: added Aleo warp route deployment configs for BAT, USDG, and ZEC
- 1298ed2: arc was added to the USDC CCTP v2 standard and fast routes and the deprecated plume leg was removed from both, and new USDC CCTP v2 standard and fast staging routes were added for mainnet testing.
- c480ac6: added Arc to the USDC/eclipsemainnet warp route and removed the Katana leg
- 3035f88: added monad to and removed sei from the USDC/mainnet-cctp-v2-standard warp route
- 21b076f: added Arc and Robinhood to the MoonPay staging USDC warp route
- 56c0ddc: added v3 ICA routers and QuotedCalls addresses alongside existing v2 deployments
- 66d29ed: Added typed inline route notices with severity, message, and transfer-blocking behavior to Warp route allowlist entries.
- fe66faf: Extend the Coti–Ethereum ETH warp route to Arbitrum, Base, and Robinhood.
- d7ca80c: Extend the Viction ETH warp route to Robinhood Chain and migrate its Viction
  owner to the current Abacus Works ICA.
- 96789f3: Update `interchainSecurityModule` addresses on 10 testnets (arbitrumsepolia, basesepolia, bsctestnet, hyperliquidevmtestnet, optimismsepolia, polygonamoy, seismictestnet, sepolia, somniatestnet, tronshasta) to match the testnet default ISM validator rotation in hyperlane-monorepo#9559.

### Patch Changes

- 8e463e7: updated Abstract, zkSync and Tempo ISM addresses for the validator rotation and current core origin lists
- dd03567: Registered Solana address lookup tables for the BAT, USDG, and ZEC Aleo warp routes.
- 41db64c: Arc gained transactionOverrides setting maxFeePerGas to 60 gwei and maxPriorityFeePerGas to 2 gwei so transactions are included promptly. Previously txs used a ~0.1 gwei tip and lingered in the mempool for up to an hour or were dropped, causing key funder IGP-claim/top-up timeouts. Gas is paid in USDC so the higher ceiling costs a fraction of a cent per tx.
- 8e463e7: corrected Celestia's ISM address to match its existing on-chain default routing module
- 8e463e7: updated core ISM addresses across 53 chains for the validator rotation and Viction governance migration
- c0ba086: Deprecate remaining H2 2026 chain removals: superseed, tac, carrchain, blast, sei, taiko, megaeth, berachain, lisk, forma.
- 1077bdf: Marked zkSync and ADI Chain as deprecated and disabled so consumers exclude them from available chains.
- 8c1decf: disconnected the plasma leg from the USDT/eclipsemainnet warp route by emptying plasma's connections and removing plasma from every other token's connections.
- ad30613: Arc's rpcUrls were corrected to https://rpc.mainnet.arc.io, replacing the unreachable https://rpc.arc.io endpoint that returned no response.
- 6fa446f: restored the Eclipse USDC synthetic mint address
- 2cc863c: updated mainnet and testnet aggregation hook factories and aggregators to support ERC20 IGP payments
- 983d830: metal's rpcUrls were rotated to make https://metall2.drpc.org the primary endpoint, with the previous https://rpc.metall2.com kept as a fallback, after rpc.metall2.com stalled while drpc served a fresh tip.
- a742d9d: updated the Solaxy ISM address to the corrected validator configuration
- 84e90ed: Replaced dead sonicsvm RPC with healthy quorum backends (official mainnet-alpha plus Helius fallback).
- 2b71f23: updated Eclipse, Solana, and Sonic SVM ISM addresses to corrected validator configurations
- 6d0c15e: The Igra route notices were changed to link the word contracts to the Igra bridge security docs.
- 73a8b47: The igra warp route notices were changed to informational severity with softer wording.
- 09aa835: The KII/kiichain rate-limited ISM maxCapacity was updated to 250K KII on all legs to match onchain state (AW-754).
- 21b076f: Extend the production and staging USDC MoonPay warp route deployment configs to Arc USDC and Robinhood USDG.
- c62df47: Re-added the original nesa-chain NES deployment as the `NES/legacy` warp route id. The `NES/bsc` id was cut over to the new nesachain deployment in #1673, so the legacy nesa (domain 41443) route was preserved under a dedicated id to keep it referenceable for relayer blacklisting while it remains paused.
- ca041a6: The Nesachain block explorer URL was updated to explorer-evm.nesa.ai.
- 8f944b8: The Nesachain RPC URL was updated to https://erpc.nesa.ai.
- 1ea15b9: updated block-time estimates for fifteen supported chains using current block history and network documentation, including sub-second intervals
- a599287: Removed all igra warp routes from the universal router engine allowlist (USDC/igra, USDS/ethereum-igra, USDe/igra, USDT/ethereum-igra, IKAS/igra, TIBBIR/igra, SOL/igra, CBBTC/igra, WSTETH/igra, WETH/ethereum-igra) so igra routes no longer surface in Nexus.
- 7fe457f: Removed the plasma leg (domain 9745) from the USDT/eclipsemainnet warp route config and regenerated the deploy artifact, and added a threshold-3 static aggregation ISM (defaultFallbackRoutingIsm + pausableIsm + rateLimitedIsm) to the EVM legs.
- 2306cc3: The tETH eclipsemainnet↔ethereum warp route was removed from the Nexus universal-router allowlist. Eclipse is sunsetting tETH (redeem-only, no new mints), and the tETH token's before-transfer hook was set to a codeless contract on Sep 11, which reverts every transfer and blocks all bridging. The route is delisted from Nexus until the token becomes transferable again.
- d5990db: Restored all igra warp routes to the warp route allowlist with a warning notice that the routes contain custom code from the Igra team.
- 47f3fa9: Restored the tETH eclipsemainnet↔ethereum warp route to the Nexus universal-router allowlist.
- d7ba403: Replace robinhood's dead Blockscout explorer (explorer.chain.robinhood.com, no TLS certificate) with robinhoodchain.blockscout.com.
- 8e463e7: updated Solaxy's ISM address for the validator rotation
- 8e463e7: updated Starknet's default ISM address for the validator rotation and removal of 81 deprecated origins
- ebc1353: Added resilient public RPC fallbacks for Starknet mainnet ahead of the discontinued Lava endpoint.
- 26fb0a5: Removed the discontinued Lava Starknet mainnet RPC and pinned the Cartridge endpoint to JSON-RPC v0.9.
- 09aa835: The USDC/aleo solanamainnet router set, the USDC/radix ethereum ISM, and the carrchain batch route bsc/ethereum hooks and ISMs were synced to on-chain state.
- 50f31f4: The LYX/lukso, USDC/lukso, MAGIC/abstract and SOLX/nitro warp route deploy configs were synced to on-chain state by adding the missing token decimals, scale and destination gas, the enrolled LYX base remote router and the still-enrolled MAGIC ronin remote router as temporary explicit mappings, the SOLX solanamainnet routing message-id multisig ISM program, and by removing the redundant MAGIC synthetic token addresses. The SOLX scale was also added to its core config. Comments documenting the base and ronin decisions were added. The `@hyperlane-xyz/sdk` and `@hyperlane-xyz/utils` development dependencies were updated to 45.0.1, so the warp route check runs on the CLI release that can read these routes.
- 2d6fa12: The tETH eclipsemainnet↔ethereum warp route was missing the `scale: 1000000000` field on its Eclipse SealevelHypSynthetic token (9 decimals bridging to an 18-decimal Ethereum collateral). Without it, consumers reading the message amount with the origin token's 9 decimals displayed transfers inflated by 1e9 (e.g. a 0.0115 tETH transfer shown as ~11.5M). The scale was added to match the sibling eclipsemainnet↔ethereum routes (weETHs, apxETH).
- 872021d: Updated the Aleo BAT, USDG, and ZEC warp route owners, CoinGecko IDs, and token logos.
- 468315c: the KII/kiichain bsc rate limit ISM maxCapacity was synced to the onchain value of 1M KII
- 3df169f: KII/kiichain ethereum rate-limit ISM maxCapacity was synced back to the onchain 250K value
- 445c0a3: the KII/kiichain ethereum rate-limited ISM maxCapacity was synced to the onchain value of 4.5M KII
- cd1b803: added the Eclipse USDC route as an Arc rebalancing path for MoonPay, rotated all MoonPay warp fee owners to Turnkey
- e6b9c05: Upgraded pnpm to 12.3.0
- 09aa835: added paused fallbackRoutingHook on all EVM legs of the USDC/aleo route that routes the aleo destination to a pausableHook (paused: true), so transfers to aleo fail immediately.
- 0ca1765: configured every EVM destination leg of USDC/eclipsemainnet to use fastpath validation for Ethereum-origin transfers with standard-validation fallback
- 396dea9: updated the USDC/radix EVM router and ProxyAdmin owners, Ethereum paused 3-of-3 ISM with the recovery blacklist, and standard/fast CCTP v2 bridges while preserving existing bridges
- 8ecf6dc: CCTP v2 standard and fast rebalancing bridges were added to the USDC/subtensor warp route deploy config, and non-ethereum EVM owners were moved to AW ICA 2.0 accounts.
- a24bd88: viction reorgPeriod was raised from 3 to 15 after two reorgs 7 and 8 blocks deep halted the scraper
- 75e2b3c: The USDC/igra RoutingFee and nested LinearFee owners are pointed to the Turnkey warp-fees key (`0xe95C605096A1AD38BaC3E5210e145952Cbdc6998`), reflecting the on-chain owner rotation.
- 08f54a2: The USDT/eni warp route nested OffchainQuotedLinearFee owners on the arbitrum, base, bsc, ethereum, optimism, and polygon collateral legs were set to the WarpFees Turnkey treasury key so a warp apply transfers fee-contract ownership to Turnkey. The tron leg keeps its WarpFees ICA.

## 26.1.0

### Minor Changes

- 9957daf: Update Hyperlane dependencies to SDK 44.0.1 and Utils 44.0.1

## 26.0.1

### Patch Changes

- 7bb6224: Zod was updated to 4.5.4 to prevent function-valued default factories from running during schema cycle detection.

## 26.0.0

### Major Changes

- 5c2e8fc: Zod was upgraded to 4.5.2, and the registry's exported schemas, SDK validation dependencies, and generated JSON schemas were migrated to Zod 4.

### Minor Changes

- 06f3313: Deploy to arc.

### Patch Changes

- 7a000cf: added dark mode logo variants for the Nesa chain and NES Warp route
- a798db2: restored the NES/bsc Warp route to the Universal Router Engine allowlist after the Nesachain cutover
- c3f91a6: Add the LUNC (uluna) and USTC (uusd) Terra Classic native-collateral warp routes (Terra Classic ↔ BSC · Ethereum · Solana) and remove the discontinued IGORFAKE, XPTV and XPV test-token routes.
- 27c1513: the bsc leg of the oUSDT staging and production warp routes is converted from a synthetic xERC20 to a collateral route backed by BSC-USD (0x55d398326f99059fF775485246999027B3197955), replacing the previous synthetic routers with the newly deployed collateral ones on staging (0x54599E9872AfC75C6bF70825B636F021641fa3a3) and production (0xc283600F0A84162C0a062f7273ABB1F8F111b40C) and relinking every other leg to them. every leg of both routes also carries an explicit scale now: 1/1 on the six-decimal legs and 1/1000000000000 on bsc so its eighteen-decimal collateral matches the six-decimal message encoding. the staging deploy config is pinned to contractVersion 12.1.0
- c389e9f: redeployed NES synthetics and moved the native leg to Nesachain

## 25.6.0

### Minor Changes

- bc87343: deployed to Nesachain; added Arc metadata and factories
- e5c21d1: Add Terra Classic (columbus-5, domain 132556) and Terra Classic Testnet (rebel-2, domain 1325) CosmWasm (cw-hyperlane) chains, plus warp route configs and deploy configs: IGORFAKE (mainnet) and XPTV, XPV (testnet).
- e6557dc: Deprecated 8 mainnet chains that are ready for removal in H2 2026. Arcadia was already disabled; marked bitlayer, hashkey, lumiaprism, matchain, oortmainnet, ronin, and sonic as disabled in their metadata.
- 5a5c44f: Aug 29 ism rotations.
- 2ba214b: Added deployment config for production Moonpay USDT-to-USDC atomic local rebalancing bridges on Arbitrum, Base, BSC, Ethereum, and Polygon.

### Patch Changes

- 79fa0db: Added underlying USDC collateral addresses and CoinGecko metadata to the CCTP V2 fast and standard warp routes.
- 3bd6f60: Added kiichain timelocks
- 86963d7: Added resilient public RPC fallbacks for Sei.
- e78f2f3: The legacy Krown Blacklist ISM configs were corrected to include their live blacklisted message IDs.
- b8e8874: corrected the Forma default ISM and Paradex protocol fee hook addresses to their live Mailbox configuration
- 02ccb84: appchain, flowmainnet, and immutablezkevmmainnet were marked as deprecated
- a8b48a2: the avalanche pagination.maxBlockRange is corrected from 100000 to 2048, which is the range the api.avax.network endpoint actually enforces on eth_getLogs
- c35734b: Recorded the on-chain interchainSecurityModule for the KII/kiichain warp route's kiichain leg. The kiichain leg was left out of #1666 while the chain was halted, but the router has the same staticAggregationIsm (threshold = all) wrapping a rateLimitedIsm (1M KII/day), a pausableIsm, and a defaultFallbackRoutingIsm as the EVM legs. The rate-limit and fallback modules are owned by the kiichain token owner; the pausable module is owned by the dedicated Turnkey pauser key. This aligns the registry with on-chain state now that kiichain is live.
- 5c043e6: Added a staticAggregationIsm (threshold = all) wrapping a rateLimitedIsm (1M KII/day), a pausableIsm, and a defaultFallbackRoutingIsm to the KII/kiichain warp route on the base, bsc, ethereum, mantle, and polygon legs. The rate-limit and fallback modules are owned by each leg's existing token owner; the pausable module is owned by the dedicated Turnkey pauser key. The kiichain leg is intentionally left unchanged for now while that chain is halted.
- 5623090: The Kiichain block explorer was switched to Blockscout (https://blockscout.kiichain.io).
- a8b48a2: the oUSDT production warp route is expanded onto arbitrum, bsc, tea and tron, and pruned to match its deploy config: the bitlayer, botanix, hashkey, linea, mantle, metis, ronin, sonic, superseed, swell and worldchain legs are removed along with every connection pointing at them. every leg is pinned to contractVersion 12.1.0
- a8b48a2: the four deactivated extra bridges on the oUSDT production warp route, two on base and two on optimism, are removed from the deploy config. their mint and burn limits are zero on chain, which the SDK treats as deactivated and therefore omits when it reads the token, so declaring them could only ever read as drift
- a8b48a2: the arbitrum, bsc, tea and tron legs of the oUSDT production warp route config are given the logoURI the other thirteen legs already carry, so the route no longer mixes tokens with and without a logo
- a8b48a2: the tea leg of the oUSDT production warp route config is unlinked: every connection pointing at tea is removed from the other sixteen legs, and tea's own connections are removed. the tea token entry itself is kept
- a8b48a2: The oUSDT production and staging warp route deploy configs are regenerated so each fee chain (ethereum, celo, bsc, arbitrum, tea) uses a RoutingFee wrapping per-destination OffchainQuotedLinearFee contracts at 5 bps instead of a single bare OffchainQuotedLinearFee. Tron keeps a single bare OffchainQuotedLinearFee at 5 bps, because a RoutingFee fan-out was prohibitively expensive to deploy on TVM. The production quote signer set is corrected to drop the moonpay signer key, leaving the sole production signer.
- 5a13f00: the NES/bsc warp route was removed from the universal router engine allowlist to stop bridging the route
- 2aca108: The flowmainnet leg of the TRUMP warp route was restored in the registry config to match on-chain router enrollment, which was never removed. This re-surfaces the leg in tooling and the Nexus UI so holders can bridge their Flow TRUMP out ahead of the Flow agent shutdown.
- 4194fe7: The Starknet Lava and Paradex mainnet RPC URLs were migrated to the JSON-RPC v0_9 spec path ahead of the Alchemy Starknet v0_8 endpoint removal on September 1.
- 1e16dfa: added the edge.provable.com/api/v2 rpc as the primary aleo endpoint and kept api.explorer.provable.com/v2 as a fallback
- b34b59e: The Eclipse USDC and USDT EVM fee leaves were updated to use offchain-quoted linear fees. The 13 Katana-origin USDC fallback fee targets were aligned from 1.5 bps to the live 10 bps configuration.
- e78f2f3: Hyperlane dependencies were updated to SDK 41.2.0 and Utils 41.2.0.
- 2ba214b: Hyperlane dependencies were updated to SDK 41.3.0 and Utils 41.3.0 for atomic local rebalancing bridge support.
- 2ba214b: katana explorer metadata was updated to use KatanaScan and the Etherscan V2 API
- 696a107: the NES warp route deploy config sets a 2/2 static aggregation ISM (pausable + default fallback routing) on every EVM leg, with the pausable module initially paused to halt the route
- 4573d75: the NES warp route deploy config now sets a fallback routing hook on every EVM leg that routes transfers destined for nesa and solanamainnet through a 2/2 aggregation hook (pausable + default), with the pausable hook initially paused to block those transfers
- a8b48a2: the oUSDT staging warp route config is pruned to match its deploy config: the bitlayer, botanix, hashkey, linea, mantle, metis, ronin, sonic, superseed, swell and worldchain legs are removed along with every connection pointing at them
- 794a6f2: The USDC/appchain-base deploy config was updated to record the appchain-team-operated MESSAGE_ID_MULTISIG ISM (0x049B9DEa8276856812129c7b146E514Dd46B6634) on the base collateral leg, replacing the placeholder mailbox-default zero address, to match the on-chain configuration set during appchain's self-host handover.
- a8b48a2: the 0g drpc endpoint is added ahead of evmrpc.0g.ai in the zerogravity rpcUrls. evmrpc.0g.ai serves no archive state, so eth_getCode at a historical block fails with "missing trie node" and the SDK cannot resolve a contract's deployment block, which makes every log-derived read on this chain throw. the drpc endpoint serves it. the explorer stays marked `other`: chainscan answers eth_getLogs with `status: 1` and an empty result rather than an error, so marking it compatible would make the SDK take that empty answer as authoritative and skip the RPC

## 25.5.0

### Minor Changes

- 1c5c7e3: Update Hyperlane dependencies to SDK 41.0.0 and Utils 41.0.0
- aa6a264: Deprecated 11 mainnet chains that are ready for removal in H1 2026. Marked the following chains as disabled in their metadata: boba, botanix, hemi, morph, nibiru, noble, peaq, plume, prom, reactive, vana.

### Patch Changes

- 6f09fb2: Recorded the deployed Cheesechain USDC collateral router type explicitly.
- deae018: Added the solanamainnet synthetic leg (owner, decimals, and destination gas) to the DIME/paradex warp route deploy config so the route can be evaluated by check-warp-deploy.
- ae0198e: Removed the ronin leg from the MAGIC warp route, dropping its synthetic token and all connections to it, and renamed the route from `MAGIC/arbitrum-abstract-ronin-base` to `MAGIC/abstract`. The universal-router allowlist entry was updated to the new ID.
- 7d05cbe: Declared Pino as a runtime dependency so published logger types resolve consistently for consumers.
- 62d783f: Configured Matchain RPC log pagination to respect its 1,000-block range limit.
- e4592c6: Pointed the USDT/eni warp route RoutingFee owners to the Turnkey warp-fees key (`0xe95C605096A1AD38BaC3E5210e145952Cbdc6998`) on the arbitrum, base, bsc, eni, ethereum, optimism, and polygon legs, reflecting the on-chain owner rotation. The tron leg's RoutingFee owner is intentionally left with governance (EVM ICA tooling cannot drive tron), and the inner per-destination fee-contract owners are unchanged.

## 25.4.0

### Minor Changes

- aaf4c69: - Add nexus and tea to default ISMs
  - Add enigma to aleo and tron
  - Add luganodes to aleo and tron
- 07ab71e: Update Hyperlane dependencies to SDK 40.0.0 and Utils 40.0.0 so `check-warp-deploy` runs a CLI that includes the warp-check fixes for synthetic `token` (monorepo #9084) and governance-ICA `ownerStatus` (monorepo #9100/#9104), clearing the false-positive On-Chain violations on the eclipse USDC/USDT synthetic legs.
- a4576a8: Deprecated 21 mainnet chains that are ready for removal in H1 2026. Marked the following chains as disabled in their metadata: ancient8, arcadia, astar, chilizmainnet, coredao, cyber, flare, fusemainnet, gravity, kaia, miraclechain, ontology, opbnb, orderly, rarichain, shibarium, sophon, stride, xai, xrplevm, zetachain.
- 656b25f: Added core deployment addresses for solanadevnet (mailbox, IGP, ISM, merkleTreeHook, validatorAnnounce). Updated the interchainSecurityModule address for arbitrumsepolia, basesepolia, bsctestnet, celosepolia, fuji, hyperliquidevmtestnet, modetestnet, optimismsepolia, polygonamoy, sepolia, somniatestnet, and tronshasta to match redeployed default ISMs.
- 0d1c760: Add Universal Router deployments to swap-capable chain addresses.

  Sources: universal-router-engine PR #42 for the shared CreateX EVM and Solana deployments, and PR #55 for the current Tron deployment.

- 7996bfe: Unenrolled litchain from the LITKEY warp route ahead of litchain deprecation. Removed the `ethereum|litchain|...` connection from every other spoke's `connections` list.
- b9e5422: Add USDC/celestia-eden-ethereum warp route deployment artifacts (Ethereum collateral, Celestia and Eden synthetics, routed through Celestia)

### Patch Changes

- 291366b: Added missing destinationGas entries for the Aleo SOL, USDC, and USDT warp routes' solanamainnet leg.
- fe308be: Updated the aleo owner for the ETH, SOL, USDC, USDT, and WBTC warp routes to the newly deployed v2 admin programs (hyp*warp_token*{eth,sol,wbtc,usdc,usdt}\_v2.aleo).
- 418056e: Migrated the ETH, SOL, USDC, USDT, and WBTC Aleo warp routes (mainnet and aleotestnet) to v2 (ARC-20) token programs, added the aleo USDC v2 config, corrected owner addresses on the aleo mainnet, aleotestnet, and sepolia legs (including the WBTC owner), and added missing mailbox and tokenType fields.
- 8c054e9: Reordered Base rpcUrls to prioritize healthy public endpoints (mainnet.base.org, base-pokt.nodies.app, base.public.blockpi.network) over the rate-limited base.drpc.org, mirroring the earlier BSC reorder.
- b947cd7: Reordered BSC rpcUrls to prioritize healthy public endpoints (bsc.blockrazor.xyz, bsc-pokt.nodies.app) over the rate-limited bsc.drpc.org.
- 561263d: Updated the arbitrum and base owners of the USDC CCTP warp routes (mainnet-cctp, mainnet-cctp-v2-fast, mainnet-cctp-v2-standard) to match the on-chain transfer of ownership from the AW Safes to the AW Interchain Accounts. mainnet-cctp arbitrum owner is now 0xaB547e6cde21a5cC3247b8F80e6CeC3a030FAD4A and base 0xA6D9Aa3878423C266480B5a7cEe74917220a1ad2; mainnet-cctp-v2-fast and mainnet-cctp-v2-standard arbitrum owners are now 0xD2757Bbc28C80789Ed679f22Ac65597Cacf51A45 and base 0x61756c4beBC1BaaC09d89729E2cbaD8BD30c62B7.
- 9719c06: Added router specific warp fees for moonpay routes
- 02adfde: Added deploy configs for the CROSS/moonpay staging warp route (USDC/moonpay-staging and USDT/moonpay-staging), deployer-owned crossCollateral mimics of the production route with default ISM, zero fee, and no rebalancing for testing.
- f766d77: Re-keyed the ctUSD/citrea route's allowedRebalancingBridges by domain id (ethereum=1, citrea=4114) to match the on-chain state.
- 07ab71e: Pointed the eclipse USDC and USDT warp route RoutingFee owners to the Turnkey warp-fees key (`0xe95C605096A1AD38BaC3E5210e145952Cbdc6998`) in the deployment manifests, reflecting the on-chain owner rotation. The tron USDT leg's RoutingFee owner is intentionally left with governance (EVM ICA tooling cannot drive tron).
- 80b00aa: Extended USDT/eni with tron
- d1df686: The interchainSecurityModule config is added for WBTC/incentiv, ETH/krown, USDC/krown, USDT/krown, PB/eni, and evENI/bsc warp routes to match their on-chain custom ISM deployments.
- 90bf0b0: Fixed the tempo native token metadata: decimals corrected from 18 to 6, and name/symbol updated to pathUSD.
- 3ea8693: Added fast validator isms to moonpay routes
- 4f62b2e: Made hyperevmscan.io (Etherscan V2) the canonical hyperevm block explorer, ahead of the Blockscout-based hyperscan.com fallback, so warp route contract verification checks run against an Etherscan-compatible explorer.
- 9b7fa21: - Fixed igra's gasCurrencyCoinGeckoId, which pointed at the unrelated IGRA governance token instead of the native iKAS gas token. Repointed to wrapped-ikas-zealous-swap so the IGP gas oracle prices iKAS correctly.
- aace15e: Pinned the Incentiv CENT, SOL, USDT, WBTC, WETH, and USDC warp route deploy configs to their on-chain state. Added the on-chain hook and interchainSecurityModule addresses that were unset in the registry, the second allowedRebalancer and base proxyAdmin owner on the USDC route, so `warp check` reconciles against chain. The ENI PB and evENI routes were verified against chain and required no changes.

  Why these changed: the Incentiv team now owns these routes and configured hooks/ISMs on-chain that the registry had left unset; on-chain is source of truth, so no security parameters are being changed here — the live config is just being recorded. All pinned collateral/synthetic hooks are AGGREGATION hooks (hookType 2). All multisig ISMs are 2-of-3 merkle-root multisig (moduleType 4); the Incentiv-side CENT and USDC ISMs are per-origin domain-routing ISMs (moduleType 1) that delegate to 2-of-3 merkle-root multisig sub-modules. Full quorum/validator breakdown is in the PR description.

- 136c3c6: Added mantle to the KII/kiichain warp route.
- 7f5af19: Pinned the `kyve` leg of the KYVE/base-kyve warp route to its on-chain collateral configuration (`type: collateral`, `token: ukyve`) to clear the check-warp-deploy ConfigMismatch. The record previously declared `type: native`, but the deployed router is a collateral token backed by the `ukyve` denom.
- 5efefe9: The LUMIA warp route config was updated to pin the bsc, ethereum, and lumiaprism proxyAdmin owners to their on-chain values, clearing the check-warp-deploy ownership mismatch.
- 3951456: Updated the MITO/mitosis warp route proxyAdmin owners on bsc and mitosis to the customer governance timelocks, matching the 2025-09-23 on-chain ownership handoff from the Mitosis customer EOA. bsc proxyAdmin.owner and ownerOverrides.proxyAdmin are now 0x1248163214D9A0D6F02932A245370D3fD9613A82; mitosis are now 0x1248163200964459971c7cC9631909132AD28C27.
- 0627679: Connected the moonpay combined cross-collateral warp config to the bsc, katana, and polygon USDC/USDT routers so the CCR route is a fully-connected mesh across all 14 tokens.
- 427cd09: Add USDC/USDT eclipsemainnet FPWR and USDC/paradex, USDC/igra, USDC/radix FPWRs as allowedRebalancingBridges for CROSS/moonpay routes across all overlapping chains (arbitrum, base, ethereum, polygon), enabling BSC rebalancing and additional bridge redundancy.
- 33638d4: Added 0x2cB236403574301029c7bDDfda133c6e0338a857 as an allowedRebalancer on every EVM leg of the USDC/moonpay-staging and USDT/moonpay-staging routes, alongside the existing MCR signer. The Solana leg is unchanged.
- a8342d6: Transferred ownership of the USDC/moonpay-staging and USDT/moonpay-staging routes from the personal deployer keys to the standard Hyperlane deployer key. EVM legs are now owned by 0xa7ECcdb9Be08178f896c26b7BbD8C3D4E844d9Ba and the Solana leg by 9bRSUPjfS3xS6n5EfkJzHFTRDa4AHLda8BU2pP4HoWnf.
- aecda8b: Removed the H/humanity warp route (bsc synthetic + ethereum collateral) as a compromised route.
- c1b7e8c: Rotated dead public RPC entries for arbitrum, base, blast, bsc, polygon, and viction, and replaced the sole (and dead) public RPC for adichain and robinhood with a live alternative. All removed entries were confirmed dead (DNS no longer resolves, verified directly against 1.1.1.1 to rule out local resolver artifacts, or the endpoint now returns 401/403/5xx) and every remaining/added entry was live-tested immediately before merge, including a 100-block Mailbox-filtered `eth_getLogs` check matching `test/health/rpc-health.test.ts`. bsc's official `bnbchain.org`/`defibit.io`/`ninicoin.io` dataseed nodes and the pre-existing `blockrazor.xyz` entry all reject that query with a block-range limit despite responding to basic calls, so they were dropped in favor of `drpc.org`, `publicnode.com`, and `blxrbdn.com` (bloXroute), which all support it. oortmainnet's sole public RPC is also dead but no alternative could be found anywhere; left unchanged.
- 8fbdd4a: Pinned the Bonk/JUP/TRUMP starknet routes' `starknet` leg `gas` to the on-chain value (5000000) to clear the check-warp-deploy destinationGas ConfigMismatch. The solanamainnet routers deliberately forward 5000000 gas to the Starknet destination, but the registry never declared an explicit `gas`, so the checker derived the EVM default `gasOverhead(synthetic)` = 64000 and flagged every solanamainnet→starknet leg.
- 5889ce0: - Added the `nativeToken.address` field to tempo metadata, pointing at the pathUSD TIP-20 contract (0x20c0000000000000000000000000000000000000). This flags that tempo's gas token is an ERC20 contract rather than a protocol-level native token, so funding/balance tooling should use balanceOf / ERC20 transfers instead of eth_getBalance / native sends.
- e5964be: Updated the Nesa chain logo.
- 1747cc2: Updated the NESA (NES) warp route token logo.
- 5685ff8: Raised `maxFeeBps` on the USDC/mainnet-cctp-v2-fast route for arbitrum (1.3→1.4), linea (11→13), and unichain (1.5→2) to match Circle's current live CCTP V2 fast-transfer fee minimums. These three chains' configured caps had fallen below Circle's live fee for their most expensive destination lane (all currently `-> ethereum`), causing `depositForBurn` fast-transfer attestations to fail with `insufficient_fee` and fall back to slow standard-finality attestation instead of fast.
- cfc750a: The USDC/subtensor warp route config was updated to record the subtensor and solanamainnet rebalancing bridges on the arbitrum, base, ethereum, polygon, and unichain collateral routers, matching on-chain state.
- 903a6c5: Added interchainAccountRouter address for viction chain.
- 7f273db: Pinned warp route gas and destinationGas config to on-chain values to clear check-warp-deploy drift for the ALEO, ETH/USDT/WBTC (radix), KYVE, tUSD, and TIA warp routes.
- 7db585d: Pinned the HOLO/bsc-solanamainnet SVM synthetic `scale` field to its on-chain value (10^9) to clear check-warp-deploy scale drift. The Solana leg has 9 decimals against the 18-decimal BSC counterpart, so the previously missing scale was being treated as identity.
- 7db585d: Pinned direction-sensitive warp route owner drifts to their on-chain values to clear check-warp-deploy ConfigMismatch alerts: Bonk/JUP/TRUMP starknet routes (starknet + solanamainnet owners) and Fartcoin/PENGU/UFD apechain-solanamainnet routes (solanamainnet owner). These records were ratified against the deployed contracts rather than the previously-assumed canonical owners.
- 0d1c760: Add a curated warp route allowlist.
- 062179e: Pinned the SVM synthetic `scale` field to on-chain values (10^9) to clear check-warp-deploy scale drift for the APXETH, CDX, ETN, GNET, SMOL, TONY, and weETHs warp routes. Each route's Solana/Eclipse leg has 9 decimals against an 18-decimal EVM counterpart, so the previously missing scale was being treated as identity.
- 4ca1138: Pinned the ethereum `ownerOverrides.proxyAdmin` on WBTC/eclipsemainnet-ethereum and USDC/ancient8-ethereum to the on-chain ProxyAdmin owner (0x562Dfaac27A84be6C96273F5c9594DA1681C0DA7, a legacy Abacus Works Gnosis Safe) to clear the check-warp-deploy ConfigMismatch. Both routes share the same on-chain ProxyAdmin (0x75ee15…), and their overrides previously pointed at the current standard AW Safe (0x3965AC…C5b6) while both the on-chain ProxyAdmin and each record's own `proxyAdmin.owner` field already used the legacy Safe.

## 25.3.0

### Minor Changes

- 5fe4dc5: Deploy to seismictestnet. Deprecate incentivtestnet.
- fc4671a: Deploy to nexus, tea.

### Patch Changes

- 3c74eb2: Backfilled USDC mainnet CCTP v2 and USDT OFT warp route configs with deploy token types.
- 3b1ba84: Mark torus availability as disabled (deprecated).
- cb1cd06: Extended moonpay route with polygon, bsc and katana
- 9c80a8b: Migrate mUSD bsc and linea routes to EvmM0Portal standard, connecting ethereum, linea, bsc and monad in a full mesh. Remove the deprecated mUSD/musd-portal-lite route.
- 584a046: Fixed moonpay bsc owner by using the bsc ica instead of safe address
- 13c8ade: chore: add changeset for turkchain files

## 25.2.0

### Minor Changes

- 965c92d: added SOL, WBTC, USDC and USDT warp routes connecting aleotestnet to solanatestnet and sepolia; updated sepolia etherscan API key
- 954ded3: added ETH warp route for basesepolia and arbitrumsepolia
- dc1a0ab: added ECO Voucher ENI 1 warp route on eni and bsc
- a1fd905: added Nesa NES warp route on nesa and bsc
- 6caf1d0: added Nexus NEX warp route on ethereum and bsc
- 556a4cc: added PB warp route on bsc and eni
- 52b2814: added predicate testnet route
- 6499d16: Update Hyperlane dependencies to SDK 35.1.0 and Utils 35.1.0
- 0bfdba1: Deployed to nesa.

### Patch Changes

- f591f81: Upgrade aleotestnet RPC endpoint from https://api.explorer.provable.com/v1 to https://api.explorer.provable.com/v2.
- 01622b5: Add mUSD (Ethereum, Monad) warp route on the new EvmM0Portal. Split mUSD into two route configs: musd (Ethereum/Monad on EvmM0Portal) and musd-portal-lite (BSC/Ethereum/Linea on EvmM0PortalLite, to be deprecated).
- 6f42435: Removed warp fees from NEX/bsc route
- 73a4fe6: Update Eden interchainSecurityModule address and add quotedCalls address.
- 095c940: Lowered katana reorgPeriod from 5 to 1.
- ae70d4a: Updated Krown reorgPeriod to finalized.
- 326ef81: migrate to latest pnpm
- 1c5daff: Lowered monad reorgPeriod from 5 to 1 to better reflect MonadBFT's deterministic finality.
- 5177063: Update interchainSecurityModule addresses across mainnet chains, add quotedCalls addresses, and mark redstone as deprecated.
- f4dc4ab: Update Zero Network block explorer to https://explorer.zero.network
- 8287b6a: The WARD/ward-base route now points at the production Base↔Warden deployment (Base 0xf09e4C8193F16019F0573F370F9A997b11f56638 ↔ Warden 0xc5ADACe5E2250e5497CF1eF7B4f100e10099e4c4).

## 25.1.0

### Minor Changes

- d6c2ebb: added moonpay route
- 5022bba: added nara chain and USDC/USDT/SOL warp routes between nara and solanamainnet
- 1ceea2c: added Ribbita by Virtuals (TIBBIR) warp route on Base and Igra
- 52f9bc9: added USDe warp route on ethereum and igra
- 260dcd8: Mark molten, artela, fluence, and zoramainnet as deprecated.
- 977c4d4: Update Hyperlane dependencies to SDK 33.0.2 and Utils 33.0.2
- 8ddc609: Update Hyperlane dependencies to SDK 33.1.1 and Utils 33.1.1
- 0581af5: Mark everclear as deprecated.
- dc12521: Mark milkyway as deprecated.
- 8708102: renamed BLEND to Fluent
- 08b134c: redeployed KII warp route on kiichain, ethereum, base, polygon, and bsc

### Patch Changes

- c945277: Update Ethereum interchainSecurityModule and add quotedCalls address; disable polynomialfi chain (deprecated)
- 8f72d82: Update Lisk logo and add dark mode variants for Lisk and Hyperliquid (hyperevm + testnet)
- 8708102: rename BLEND token name to Fluent
- 3464a9e: Avoid importing the SDK root from registry runtime modules so bundled services do not pull unused SDK protocol artifacts.
- 254dc69: Update scale for bsc in VRA/bsc-ethereum from 10 to 1
- 3866723: Enable missing connections for USDT/eclipsemainnet route
- 502db64: Updated Safe transaction service URLs to current Safe-supported API endpoints.
- a4801f0: Added missing scale field to USDT/eni, update deploy file to .yaml
- c7b1d53: Added coinGeckoId to USDC/lukso
- 71cded3: Fix USDnr token logo
- c36267e: Removed connections to fraxtal in EZETH/renzo
- f716ca7: Updated Zero Network RPC URLs to use Zerion and dRPC providers.

## 25.0.0

### Major Changes

- 798d33a: Rename USDT/eclipsemainnet-ethereum-solanamainnet route to USDT/eclipsemainnet and extend route

### Minor Changes

- ea3b41c: added BLEND warp route on Fluent (collateral) and Solana (synthetic)
- f3ed361: added KII warp route on kiichain, ethereum, base, polygon, and bsc
- 54fe917: Added missing scale fields to warp route config files for TRUMP, USDC (aleo, carrchain, matchain), USDT (aleo, carrchain, eclipsemainnet), and WBTC (carrchain) routes. These are needed by the UI and SDK to correctly compute destination amounts for routes with different decimals.
- ab1ae00: added SOL warp route on solanamainnet and igra
- 44df768: added USDS warp route on ethereum and igra
- eea67a7: added USDT warp route on ethereum and igra
- 232b400: added WETH warp route on ethereum and igra
- 305d3f2: Update Hyperlane dependencies to SDK 31.0.0 and Utils 31.0.0
- f0c3369: Update Hyperlane dependencies to SDK 31.1.0 and Utils 31.1.0
- 8e80f68: Update Hyperlane dependencies to SDK 31.2.1 and Utils 31.2.1
- 6933fa5: Update Hyperlane dependencies to SDK 32.0.1 and Utils 32.0.1
- ed3a4b8: Extended eclipse usdc warp route to katana and bsc
- 9061e91: Remove withdrawal capabilities for zircuit, blast, swell, taiko, berachain and sei for EZETH/renzo
- 5f9a4de: feat: added testnet cctp v2 fast transfer warp route for testing
- 5084ac3: Removed v2 suffix from hyperevm block explorer api url + added monadscan explorer info
- 8eecd1d: Remove wM routes between Ethereum, Linea and BSC
- 709f357: Added USDT/oft-legacy collateralOft warp route deployment artifacts for ethereum, arbitrum, and tron using LayerZero Legacy Mesh OFT bridge contracts.
- 4d4deeb: Added USDT/oft collateralOft warp route deployment artifacts for ethereum, arbitrum, and plasma using LayerZero OFT bridge contracts.

### Patch Changes

- fae314d: CI warp route checks were switched from the Docker-based infra script to the published Hyperlane CLI, with the CLI version pinned to the registry's SDK dependency.
- 72e1e69: The warp deploy check was updated to exempt M0 artifacts from deploy-config enforcement.
- 63de335: Added missing scale fields to USDC/eclipsemainnet warp route config tokens to match the scales defined in the corresponding deploy file.
- e3725bb: swap ctUSD logo from jpg to svg
- 0fdb3e8: rename BLEND token name to Fluent in configs
- 590bf23: rename BLEND token name to Fluent
- 9ba14fe: Update CCTP warp route config
- 7defecd: Migrate wM (Mantra, Soneium) and USDSC (Ethereum, Soneium) warp routes to the new EvmM0Portal. Split wM into two route configs: wrapped-m (Ethereum/Mantra/Soneium on EvmM0Portal) and wrapped-m-portal-lite (BSC/Ethereum/Linea on EvmM0PortalLite, to be deprecated).
- 65ccf42: Fixed usdc fpwr metadata
- 42133ee: Add USDnr (Nerona USD) warp route between Ethereum and FLuent using EvmM0Portal standard
- d5132be: update USDnr logo

## 24.3.0

### Minor Changes

- 50dbbde: added cbBTC warp route on base and igra
- 4bcf8c8: added iKAS warp route on igra and ethereum
- 8db446a: added USDC warp route on arbitrum, avalanche, base, ethereum, igra, optimism, and polygon
- 9e39b85: added wstETH warp route on ethereum and igra
- 4b67326: April 2nd multisig batch.
- 3f790c7: Mark 17 chains as deprecated: story, merlin, degenchain, dogechain, tangle, harmony, superpositionmainnet, arbitrumnova, polygonzkevm, aurora, fantom, b3, bsquared, scroll, zeronetwork, moonbeam, arcadiatestnet2.
- 01002be: extended paradex usdc route to hyperevm
- 9f323e6: Added 1Piece/eni deployment artifacts
- 7449c91: Deploy to mocachain, tempo, fluent, kiichain.
- a2b0063: Updated tron & tronshasta explorer family to tronscan
- 178b511: Allow merged registries to tolerate recognized not-found read misses when another registry succeeds, while still throwing when every registry misses.
- cf2bd52: feat: added RISE/bsc-ethereum warp route

### Patch Changes

- 423f682: Replace ESLint and Prettier with oxlint and oxfmt for linting and formatting
- 057e756: The sealevel ISM addresses are updated for eclipsemainnet, sonicsvm, and soon after the multisig ISM redeployments.

## 24.2.0

### Minor Changes

- ec39218: Update Hyperlane dependencies to SDK 29.1.0 and Utils 29.1.0
- b7bcf3a: Added solana token to dime warp route artifact
- d308b20: Add warpRouteId to M0 Portal tokens (mUSD, wM, USDSC) for disambiguation of tokens sharing the same addressOrDenom on the same chain.
- 5fae0f5: Add eUSD/celestia and eUSD/eden deployments artifacts
- 8298973: feat: add BNB/eni warp route
- 3cc11b0: Tron mainnet deployment.

### Patch Changes

- 5e5ae6a: Update arbitrumnova block explorer from Arbiscan to Blockscout
- 564de5a: Use GHCR monorepo image for check-warp-deploy CI
- 39c3d14: mar19 ism updates.
- 8b00c2b: The registry toolchain was updated to TypeScript 6.0 while staying off TypeScript 7.0 deprecated tsconfig options.
- 6d724f5: Tron and Tronshasta metadata updated to use HTTP REST API endpoints (`walletUrls`/`walletSolidityUrls`) instead of gRPC endpoints (`grpcUrls`/`solidityGrpcUrls`).

## 24.1.0

### Minor Changes

- 8d947a4: Update Hyperlane dependencies to SDK 26.0.0 and Utils 26.0.0
- 69c058b: Update Hyperlane dependencies to SDK 27.1.0 and Utils 27.1.0
- 92e4a2a: Fix usdc symbol on ethereum for citrea usd
- 19ca1de: Add QUILL/eni deployment artifacts
- 43c3bd4: Deploy to igra mainnet, update mantra native token.
- e44369a: DIME testnet & mainnet deployment
- f498cc0: Add Syscoin NEVM chain
- 070a656: Tronshasta deployment
- e093770: Added ctUSD warp route deployment artifacts
- 7c51374: Deployed USD1 warp route bsc <> eni

### Patch Changes

- c597206: Add gnosisSafeTransactionServiceUrl for igra
- 44703dd: Fix starknet gasCurrencyCoinGeckoId to use correct id
- 2594a2b: Updated supported svm chains to include native token metadata denom to support svm tooling in the cli

## 24.0.0

### Major Changes

- ddc6844: Update and extend the viction route. Rename warp route id and removed old files

### Minor Changes

- d49cb0d: Extend eclipse USDC to avalanche, ink, linea, monad, world, uni
- 7f01376: Update hyperlane packages to latest
- a7cd6cd: Deploy ETHSTAGE/stage warp route
- 3fae0c7: Extended ETH and USDC Krown warp routes to Base
- 4350579: re-enable somniatestnet
- 748f7db: Re-Enroll Solana leg for ALEO/aleo
- b93357a: Add ETH/paradex & ETH/paradexsepolia warp route
- 471c4fa: Enable modetestnet again

### Patch Changes

- 748f7db: fix Aleo USDC connections
- 1e75175: Add dark mode logos for chains and tokens
- 9745c3f: Update USDT/eni connections to allow only bsc <> eni
- 7b92d0b: Update Eden default RPC to https://rpc.eden.gateway.fm
- fb80908: Added USDTSTAGE warp route deployment across ethereum, arbitrum, plasma, mode, and solanamainnet.

## 23.14.0

### Minor Changes

- cd597f7: Update Hyperlane dependencies to SDK 25.0.0 and Utils 25.0.0

### Patch Changes

- 9ba7c9b: Added inline PR comments skill and simplified Claude review workflows to use skills directly.
- 2e10890: Updated Claude CI workflow model to opus 4.6 and made model IDs configurable via env vars.

## 23.13.0

### Minor Changes

- aa1699c: Aleo USAD Warp Route
- a5ba363: Add ROAM/eni route artifacts
- 4afca0d: Transfer ownership of ETH/aleotestnet to Aleo team

### Patch Changes

- 6c02508: Updated inEVM ISM on Ethereum for inEVM USDT and USDC deploys
- e55f252: Make ROAM logo more compact

## 23.12.0

### Minor Changes

- 9dd5541: Remove Neutron from TIA mantapacific warp core
- 0479b83: Update default ISMs on viction, ontology. Migrate ontology to v2 ICAs.
- ea47535: Add metadata for the ALEO synthetic token on Solana.
- ad2fafa: Deploy to eden mainnet.
- 0e15ab9: Add MegaEth extension for EZETH
- b0d88c3: Added write support for HttpClientRegistry with new methods: addWarpRoute(), addWarpRouteConfig(), and getWarpDeployConfigs(). Exported WarpRouteIdSchema with regex validation and WarpDeployConfigMap type for HTTP server integration.
- 95eedea: Transfer ownership to DEPLOYER for USDCSTAGE/eclipsemainnet + update mainnet v2 fast bridge
- a3977ef: Added new Krown warp routes for BNB and WBTC
- a803852: Migrate to node 24.
- de59933: Add warp routes for Warden Protocol
- 980d176: Add ENI eth/wbtc/usdc/usdt warp routes.
- c6c5010: USDC/eclipsemainnet ownership transfer
- 555c1b6: Deprecate testnets: auroratestnet, basecamptestnet, carrchaintestnet, citreatestnet, giwasepolia, megaethtestnet, modetestnet, monadtestnet, neuratestnet, nobletestnet, scrollsepolia, somniatestnet, subtensortestnet.
- 1e73372: Add ALEO (Aleo -> Sepolia) route
- db6134b: Update LYX route owner and proxy admin configs
- 74d5d19: Aleo Warp Routes (USDC, USDT, WBTC, ETH, SOL, ALEO)
- 6eec27d: extend USDCSTAGE/eclipsemainnet
- a0b58b8: Deployed krown native token warp route to allow bridging from and to ethereum
- b54167e: Update warpRouteId for superseed route, update ink leg with new USDC and update rebalancing bridge to use CctpV2 for the route
- 7824a57: extend USDC/eclipse to arbitrum, base, optimism, polygon, unichain, + upgrade ethereum router + enable MainnetCCTPV2Standard and MainnetCCTPV2Fast bridges
- 075e7f9: Add testnet Aleo USAD route
- fa809df: Add megaEth gnosisSafeTransactionServiceUrl
- 08cfa06: Add USDC/ethereum-lukso warp route
- 7ceb0ec: Update default ISMs.
- c7f134c: Remove ink connection array in superseed route

### Patch Changes

- 3794b21: Added AGENTS.md for AI coding assistant compatibility
- 13dc9d1: Update HyperEVM block explorer
- 6988266: Use BTC logo for BTCB token in WBTC/carrchain route
- db4e3e0: Add USDC logo to CCTP v2 warp routes
- 3a7aa2d: Added registry vs on-chain and config getter sync checks to CI
- 28776b9: Added Claude code review workflow and skill
- fc9c94d: Mark astarzkevm and infinityvm as unavailable
- 7783185: Fix Base blockpi RPC URL
- 4b2c979: Use correct BTCB symbol for BSC portion of WBTC/carrchain warp route
- 0ee6eb6: Rotate lukso RPC
- 1c02368: Fix check-warp-deploy workflow for fork PRs
- e5bbb1a: Promote base drpc as first one for base `rpcUrls`
- b3df0ac: Import yamlEslintConfig from @hyperlane-xyz/utils instead of defining inline
- a27756f: Enable withdrawals from Krown warp routes (ETH, USDC, USDT)
- a27756f: Transfer Krown warp route ownership to Krown team and add coinGeckoIds for collateral tokens
- 8b19dec: Update CCTP v2 fast fees
- 5adc75c: Add new Paradex public RPC endpoint
- e8af370: Update aleo, paradex validators on selected default ISMs.
- 824d553: Add availability disabled metadata to deprecated chains
- a7b072d: Remove neutron from mantapacific TIA warp route
- a1827cd: Upgrade mainnet-cctp-v2-standard contract version.
- 555bf8d: Update solanamainnet interchainSecurityModule address
- 0044f34: revert USDC/paradex extension

## 23.11.0

### Minor Changes

- 008d243: Deploy to citrea mainnet
- 4bdf0f1: Update default ISMs.
- 25651cf: Deployed the METIS/lazai warp route
- 366a1e1: Add warp route artifacts for: USDC/krown, USDT/krown, ETH/krown, and add correct RPC URL for krown.
- c8eb1a5: Add warp route artifacts for: USDC/carrchain, USDT/carrchain, WBTC/carrchain & WETH/carrchain
- 03ec6e2: Deploy to eni, krown.

### Patch Changes

- 9ad57e6: Update Krown URL
- c1c30be: fix: update kyve gasprice
- bd09606: Update Mantra chain displayName to be uppercase
- 6bf1fa6: Remove flowmainnet from trump leg
- a71b036: Update krown reorgPeriod from 1 to 5.
- 4e7f57b: Update CCTP v2 fast deployment artifacts
- 0957895: Deprecate svmbnb.
- 804f757: Hide collateral legs connection for carrchain routes
- 9537933: Update megaeth RPC URL to https://mainnet.megaeth.com/rpc

## 23.10.0

### Minor Changes

- 6b23a2a: Remove form connections from TRUMP route
- 155f133: Aleo mainnet deployment

### Patch Changes

- fad742d: Deprecate form, injective, mint, neutron, milkywaytestnet.
- 725e5b0: Extend MAT with Base.

## 23.9.0

### Minor Changes

- 28397a1: Update Hyperlane dependencies to SDK 20.1.0 and Utils 20.1.0

## 23.8.0

### Minor Changes

- 25efdb9: Update Hyperlane dependencies to SDK 19.11.0 and Utils 19.11.0
- 8150caf: Update default ISMs.
- 2a6e862: Added aleo testnet metadata
- c3183b7: Migrate from Yarn to pnpm and fix phantom dependencies
- 03a4a22: Extended XRD/radix route to base
- ea59bdc: Paradex & Starknet defaultIsm validator rotation
- 2f0c68e: Remove connections from paradex and starknet in USDC/paradex route
- 7e06d37: Add Stable connection to EZETH. Update xlayer, monad, plasma, stable gnosisSafeTransactionServiceUrl

### Patch Changes

- bef4818: Remove incentiv gas price override
- b220cbe: update flowmainnet gas price
- a47d94b: Remove llamarpc from Ethereum RPC list
- f161786: Re-add starknet connections to USDC/paradex route
- 5d376a7: Adds coinGeckoId to subtensor USDC config

## 23.7.0

### Minor Changes

- 4513728: - Add warp routes for wM on Ethereum <-> Mantra
  - Update previous images of wM and USDSC from PNG to SVG format
- 52467cf: Deploy to somnia, lazai.
- 719493d: Deploy to megaeth, stable, adichain. Update ISMs on other chains in the batch (somnia, lazai).
- ef1abc6: Add BEST token warp route deployment artifacts

### Patch Changes

- e285be2: Disable inevm.
- b143d98: Modified token name from EDEN to TIA for edentestnet
- 177f009: Registers Dymension mainnet chain
- b5b9a92: Re-add monad legs to ezeth prod.
- 0326984: fix filename `address.yaml` -> `addresses.yaml` for LUKSO Testnet + update logo

## 23.6.0

### Minor Changes

- 11f92e4: add wM and USDSC warp routes across ethereum, bsc, linea and soneium

### Patch Changes

- 643ca3b: Update monad public rpc
- 533b6f1: update celestiatestnet grpc urls

## 23.5.0

### Minor Changes

- 265538c: Deprecate sovachain, holesky.
- 1db1d84: update pulsechain usdc route to add avalanche, optimism and unichain
- 6942fe2: Update Hyperlane dependencies to SDK 19.9.0 and Utils 19.9.0
- 2030010: Added BNB <-> hBNB warp route, BSC to Radix
- 573c540: Remove custom ISM from initially deployed Warp Routes.
- 91730ec: Add USDC/incentiv artifacts
- 1f2f92d: Update hyperlane deps to 19.8.0. Add CCTP version to mainnet and testnet cctp configs to confirm to the latest schema.
- 0573034: Add POG coin warp route deployment artifacts
- f43ca15: Remove faulty RPC on base
- 050357a: Deploy CCTP v2 warp routes
- ecf145d: Update EZETH configs to include plasma
- e9d17c9: Add mantra usdc deployment artifacts
- e2b91ed: Add CENT/incentiv artifacts
- 201d09f: Updated starknet sepolia RPCs
- 87688b6: Deployed XRD warp route between ethereum and radix
- faea4d7: remove deprecated starknet RPC
- d8e20e5: Add USDCSTAGE/eclipsemainnet route
- 0051abe: Add WETH/incentiv yield route
- b08f954: Adding Celestia Devnet + Eden Testnet to the registry
- 2832953: Add Warden Protocol
- fbe530e: Deprecate cheesechain.
- 43e278f: Add incentiv USDT yield route
- 57f2277: Add WBTC/incentiv warp route artifacts
- 6c186fe: Update to new staticAggregationHookFactory implementation, update default hooks.
- 5e0a702: Remove trailing slashes from block explorer urls
- 2e08c55: Add LITKEY warp route deployment artifacts
- 09b859f: Deploy to sovachain. Deprecate proofofplay.
- 6eebb79: Add Ink, Monad, and Xlayer for EZETH
- 8cf4bce: Add ustd/mantra warp route deployment artifacts
- 7005645: Add SOL/incentiv-route, update transactionOverrides for incentiv
- a687c25: Add CARR configs and logo
- bd67600: Adds routes to Base for MAGIC and SMOL.

### Patch Changes

- ce1882d: Add missing entries to Radix addresses to comply with Zod schema.
- 6491eb7: Fix gitleaks setup.
- bf44bc6: Remove connections to monad for ezeth prod route
- fe8252a: Update incentiv RPC url
- 257e473: Update Renzo configs to use ownerOverrides
- f1db8fb: Extend TIA/mantapacific
- 5555be3: Deploy USDC/radix
- 0d73b8c: Update litchain/LITKEY gecko IDs.
- ca2bca6: Update incentiv owner to SAFE
- bd90760: Refactor TIA/arbitrum
- 45072bb: add BSC <-> Linea warp routes for mUSD
- f7550d1: feat: Add mUSD route config
- f32f809: Remove arbitrum leg from CARR/carrchain
- af7b233: Deploy Mantra ETH, WBTC & HYPE.
- 93a21a9: Add LITKEY metadata.
- 49aa1ed: Update incentiv logo with correct one

## 23.4.0

### Minor Changes

- 2600b94: Deprecate legacy sova network. Update default ISMs.
- 9cbeb15: Add CoinGecko ids for DOG, ES, KLC, OORT, RCADE, SEDA, SOLX, SUPR, TAIKO.
- 5547eb8: Update galactica/GNET coingecko IDs.
- d4984b3: Add ETN configs
- c0a9512: added matchain eurc deployment artifacts

### Patch Changes

- 00c3050: Add SOL/radix

## 23.3.0

### Minor Changes

- 4ca7139: Add Electroneum USDT
- c80c9fc: Add solaxy USDC warp route deployment artifacts
- 490a01d: Deploy to incentiv, monad, carrchain, litchain. Deprecate snaxchain.

### Patch Changes

- b12008a: Update Electroneum USDC owner to ICA

## 23.2.0

### Minor Changes

- 5dc3ab8: Officially deprecate legacy lumia mailbox.
- 5e91a58: Deploy to zerogravity, sova, mantra.
- ed3a0cf: Add TIA warp routes for Abstract, Arbitrum, Base, Eclipse, Solana & Ethereum.
- 70d6bd9: Update solanamainnet ISM.
- 580aa28: Enroll sova, zerogravity, mantra on default isms.
- a52f33b: extended USDC/matchain to Ethereum and Base with rebalancing support
- 0447d9b: Add radix warp routes
- aeec7c2: Extend the UBTC route to ethereum
- 927498c: Fix `HOLO` decimals.
- 98d6450: Deploy to giwasepolia. Deprecate infinityvmmonza testnet.
- 6a6543b: Deploy on plasma, electroneum.
- 902188d: Deployed USDC warp route on pulsechain
- a852bec: Remove neutron connection for TIA/arbitrum-celestia-neutron
- 09fa9df: Add blockExplorers for mitosis and update owners for MITO/mitosis route
- 6d5585b: update luksotestnet config addresses
- e153c1d: Update dependencies and include radixdashboard as an explorer
- 88fea43: Deprecate support for alephzeroevmtestnet, bepolia, flametestnet, formtestnet, inksepolia, sonicblaze, odysseytestnet, superpositiontestnet, unichaintestnet, chronicleyellowstone, weavevmtestnet, abstracttestnet, soneiumtestnet, connextsepolia, ecotestnet, plumetestnet2
- b2f06a3: Add gnet warp route artifacts
- 7e84145: Deprecate alephzeroevmmainnet, game7, infinityvmmainnet.
- afb1a21: Add electroneum USDC config
- 99ad40d: Add ETN token metadata and logo for Solana
- 1a1296e: Extend oUSDT to 0G.
- 0189f5d: Add Tatara and RISE Testnet

### Patch Changes

- f3a3190: Add Celestia to TIA/arbitrum-neutron.
- d459b4e: Add HOLO deploy artifacts.
- e1d5a18: Add TIA/celestia-eclipsemainnet
- 3e38532: Update the logorUrl and coinGeckoId to the correct config for electroneum USDC
- c92df04: Update Pulsechain blockExplorers apiUrl and url
- 0e086e3: Updates the oXAUT bridge limits for avax, celo, ethereum, worldchain and base config
- 3a36de5: Deprecate alfajores, as it's being replaced by celosepolia
- c573015: Update default ISMs after validator rotations.
- 490b292: Update oXAUT base owner to AW safe
- 94d13b5: update zircuit reorg to 10mins
- 90fd4b6: Update default ISMs to enroll plasma, electroneum.
- d3cc03f: Add mito coingecko id
- fc745b9: Add KING Ethereum <> Coti config.
- 2fbe811: Add HOLO metadata.
- 107b66e: update zircuit reorg period

## 23.1.0

### Minor Changes

- 64cbc0e: updated tgt route artifacts to have the correct ownership config
- ba21821: add money sonicsvm deployment
- d238ff7: Add stokenet metadata
- 46ed9a9: Deploy to celosepolia, incentivtestnet.
- ab01078: Add LYX/lukso-ethereum warp route
- 9fd55be: add INVT warp route
- a84d8ac: Redeploy on pulsechain.
- 0cb4553: Enroll radixtestnet to sepolia defaultIsm
- abf5e96: Add radix chain

### Patch Changes

- f32a750: Rename radixstokenet -> radixtestnet
- 0416859: updated decimals in some SOL warp routes to satisfy stricter warp checker rules
- f241bd3: add PROM CoinGecko-id
- 1fb6974: updated decimals in some warp routes to satisfy warp checker rules
- f7bd10d: Set zircuit reorg period to 45.
- 668839e: Add pumpBTC.stk

## 23.0.0

### Major Changes

- a56736e: Bump hyperlane-xyz/sdk hyperlane-xyz/utils versions

### Minor Changes

- 6fb1fef: Update default ISMs on some chains to enroll mitosis.
- a45326c: Deploy MITO/mitosis route.
- 8224f8e: Update metadata of deprecated chains.

### Patch Changes

- 525fd39: Added logo to USDT/matchain warp route
- a56736e: Add velo XERC20 type to oUSDT

## 22.0.0

### Major Changes

- f7cfec3: Deploy new ICA v2 routers: https://github.com/hyperlane-xyz/hyperlane-monorepo/pull/6475

### Minor Changes

- 732cd1c: Add USDT/matchain warp route deploy artifacts
- 5659860: Deploy to mitosis.
- 496eb70: Enable oUSDT on UI for bitlayer, mantle, ronin, sonic.

### Patch Changes

- e7b9fa0: Update default ISMs on ethereum, arbitrum, base, abstract.
- 1d32c2f: Add velo XERC20 type to oUSDT
- 76812e2: Update oXAUT config to include base chain
- 8d57bc5: Remove arbitrum connection for SMOL route, update owners for SMOL and MAGIC

## 21.1.0

### Minor Changes

- 45eca7d: Add MAGIC arbitrum/abstract/ronin route. Add SMOL arbitrum + abstract routes.

### Patch Changes

- cea2b10: Add solana `collateralAddressOrDenom` to SMOL route
- 9a36c26: Replace USD₮ for USDT in ethereum ouSDT/production route

## 21.0.0

### Major Changes

- 7c9f61c: Deprecate chains bouncebit, conflux, conwai, deepbrainchain, duckchain, evmos, flame, nero, rivalz, rootstockmainnet, sanko, telos, unitzero, xpla, zklink

### Minor Changes

- 10e8bce: Migrate oUSDT ownership to timelocks.
- e3eaf21: Add Celestia Mainnet configuration

### Patch Changes

- 85ac73b: Update TGT owners
- e94b324: Transfer USDC-paradex ownership.
- 3d353f7: Add foreignDeployment to Starknet routes.

## 20.1.0

### Minor Changes

- 30443a6: feat: torus warp route
- d585bf6: Add USDC matchain configs
- 0f20cff: add blockscout explorers to oUSDT realted chains

### Patch Changes

- d66da9b: Deploy PUMP/starknet
- 1ad0cf3: Update proxyAdmin config on ancient8 usdc route to sync it with current config

## 20.0.0

### Major Changes

- 9c577a4: Removed subtensor usdc outdated artifacts that were replaced by stable warp ids ones

### Minor Changes

- 71209b5: Add VRA/bsc-ethereum artifacts
- 1207721: Add get warp deploy to fetch from the Server. Also, update get warp core to fetch from the updated route.

### Patch Changes

- f1c0422: Add edgen coingecko-id
- 8116fd7: Update metal safe tx service url.
- a4e2dea: Fix typo for HttpClientRegistry route /warp-route/core

## 19.4.0

### Minor Changes

- 94b5167: Added the PUMP/eclipsemainnet warp route

### Patch Changes

- d9f0d03: Remove botanix tx overrides
- 23336e2: Update oXAUT ownerOverrides.collateralToken to the top-level owners
- f8af54f: Update default ISMs on arbitrum, base, ethereum, mode.
- 06c2b8a: Update celo metadata
- d925022: Update oXAUT owners to AW safes

## 19.3.0

### Minor Changes

- dfa6782: update paradex defaultISM
- dd21180: Remove treasure and trumpchain warp routes.
- 4c95328: Update katana public RPC. Update default ISMs.
- 8948b4a: Added PUMP metadata and logo
- 2f45f38: Update superseed with CCTP rebalancing and add connections

### Patch Changes

- 9359431: Extend oXAUT to Avalanche
- 532664a: Remove SDK code imports

## 19.2.0

### Minor Changes

- d8a2a57: update usdc paradex route to be rebalanceable
- d5a2f9c: Add HttpClientRegistry (IRegistry) implementation
- 968f0f4: extedended subtensor usdc route to unichain, arbitrum and polygon

### Patch Changes

- 55ea7b9: Add SEDA route
- c4e12fd: Fix paradex `chainId` in metadata

## 19.1.1

### Patch Changes

- 5cb131b: Update Celestia Testnet grpc endpoint
- 994cf31: Add TIA testnet.

## 19.1.0

### Minor Changes

- f582af6: update solx route to extend to solaxy

## 19.0.0

### Major Changes

- 6759d87: update eclipse route to extend to solana mainnet and renamed artifacts to use stable warp ids

### Minor Changes

- 1f0f1d3: Remove old lumiaprism route and add `logoURI` to USDC/lumia
- 292dc47: Deprecate guru.
- 53b1614: Added SOL warp route between solana and starknet
- 2633756: Update paradex & starknet default ISMs
- 684a943: Add RCADE/arbitrum-bsc deploy artifacts
- cc22a1e: Add JUP warp route between Solana and Starknet
- 95ed85c: Add USDC paradexsepolia route
- b48f662: Deploy to galactica, remove kroma.
- 5632574: Update block times for arbitrum and optimism
- 512322c: Deploy to xrplevm.
- 3219e7c: Add Bonk starknet.
- dc622e6: Added Paradex USDC route
- 67d47e8: Add metadata for chain celestiatestnet
- 57e6444: Add TRUMP starknet.

### Patch Changes

- ac25cf9: Add CCTP warp routes
- 162799f: Add collateralAddressOrDenom and logoURI to USDC mainnet cctp config
- 6d24338: Extend lumia USDC with CCTP rebalancing
- 30a1387: Remove zan RPC from starknet metadata because it causes issues when getting tx status
- df92d90: Fix botanix logo missing xmlns attribute
- bfdb552: Update and fix coingecko ids for LOGX, AIXBT, MINT, ELIZA, MEW and Pnut
- a8f9610: Update arb/op block times.

## 18.0.0

### Major Changes

- f185f9a: Deprecate arthera, trumpchain, real.

### Minor Changes

- 5d4c567: Extend oUSDT to ink, swell, botanix.
- f12bfab: Deprecate rometestnet1, rometestnet2.
- 209d3c1: Add Humanity configs
- ae339bc: Deploy to TAC.
- e74e238: Add availability metadata for deprecated chains.
- bcc4abb: Deployed warp route for DREAMS between Solana Mainnet and Starknet.
- 8717bb1: Add Solaxy chain
- c8473f3: Deployed warp route for Fartcoin between Solana Mainnet and Starknet.

### Patch Changes

- 65bced3: Add TOBY Coingecko Id
- 28bc40c: Update oXAUT core config name and symbol for ethereum

## 17.8.2

### Patch Changes

- 711b4f3: Update oXAUT deployment configs with new xERC20 deployment due to incorrect name and symbol

## 17.8.1

### Patch Changes

- 2441da0: Add oXAUT logo

## 17.8.0

### Minor Changes

- bb65614: Deprecate rometestnet. Redeploy on rometestnet2.
- 1c2c4bf: Add wpFLT/fluence route
- 959229b: feat: extend ubtc warp route
- 7e961cc: add solaxy warp route deployment
- c93222c: Added ETH warp route between starknetsepolia and sepolia
- c33afad: Add oXAUT configs

### Patch Changes

- fb9acb2: Use correct fluence network coingecko id.
- a6aa495: add coingeckoid to ubtc

## 17.7.0

### Minor Changes

- 04ed384: Add TOSHI

## 17.6.0

### Minor Changes

- 1c2cf5e: Add Matchain configs
- 1de5cb2: Update default ISMs on botanix, katana, arbitrum, avalanche, base, ethereum, linea, mode, optimism, polygon, sonic.
- dbd45f1: Add FLT/fluence route

### Patch Changes

- 6379fde: Paradex NativeToken denom valid 32bytes

## 17.5.0

### Minor Changes

- 0668adf: add Taiko Token https://taiko.xyz
- d059cee: Updates starknet & paradex endpoints to v8
- f000dae: add `noble` metadata and addresses to chains

## 17.4.0

### Minor Changes

- b6dab1b: extended kySOL route to sonicSVM

## 17.3.0

### Minor Changes

- e158598: Added custom YAML sorting rules from @hyperlane-xyz/utils to standardize registry file array ordering.
- c737841: Extend oUSDT to bob, hashkey.

## 17.2.0

### Minor Changes

- ab66e3d: Extend wfragSOL and wfragJTO.
- a157223: Add adraSOL deploy config.

### Patch Changes

- 4fa604e: Add adraSOL metadata.
- c1986af: Update to Hyperlane SDK 13.2.1.

## 17.1.0

### Minor Changes

- 35c8e77: Update GithubRegistry getWarpRoutes to fetch combined warpRouteConfigs.yaml file
- 2b679ca: Added edgenchain config
- bec384b: added ozean poseidon testnet
- ee66a9b: Deploy to botanix, katana. Update arcadia gecko ID.
- e6462f7: Added core deployment to paradex

### Patch Changes

- a7709f7: Remove treasuretopaz testnet.
- 191d00e: Update Renzo EZETH protocol fee values to match onchain
- 22ff449: Add wfragBTC.

## 17.0.0

### Major Changes

- 432c8eb: Update tUSD warp route to Nucleus owners

### Minor Changes

- d485bfe: Remove Arbitrum from SMOL route and update configs

### Patch Changes

- d1d05e5: Rename EZETH prod and stage file names to renzo-prod and renzo-stage respectively
- f7a13c5: Update starknet's coingeckoId to be ethereum
- 4074d49: Updated starknet domainId

## 16.1.0

### Minor Changes

- 07b28b1: Added bbSOL/solanamainnet-soon warp route
- 62851e3: Added chain metadata for starknet

### Patch Changes

- 9ce0b51: Add wfragBTC metadata.
- fed0fdd: Update build.ts to create the correct warpRouteConfigs.yaml (without the shortnames)
- 74adbaa: Switch from STRK to ETH as starknet's native token
- e1d8fc7: Added IGP (zero address - doesn't exist yet)

## 16.0.0

### Major Changes

- d8c5039: Update Warp Core Config warp route Id generation logic to accept a specified warpRouteId, use the a synthetic token, or fallback to original chain names algo. Related util functions such as createWarpRouteConfigId no longer contains warpRouteId generation logic and instead only accepts a symbol and label. The logic has been moved to warpRouteConfigToId static method.

### Minor Changes

- 8a097f3: Add REZ extension config for Unichain
- 5e10fb5: Add logoURI to missing ETH routes

### Patch Changes

- db7d740: Add TGT coingeckoId

## 15.11.0

### Minor Changes

- 4a7a13f: Add test to ensure Starknet chains have reorgPeriod of 1
- e0a0fa5: Added metadata.json and logo for bbSOL
- 397da55: Add USDN warp route deployment on Aurora testnet.
- 1c2ae01: Include combined warp route configs in repository

### Patch Changes

- 4a7a13f: Fixed starknetsepolia BlockTime & adjusted reorgPeriod for Starknet chains

## 15.10.1

### Patch Changes

- 1e37082: Updates the FileSystemRegistry to not throw when adding a warp route configuration. This essentially removes the need for an update function.
- 331ff5f: add coingecko-id for DAI

## 15.10.0

### Minor Changes

- f36b3c4: Add CHILL warp deploy

## 15.9.0

### Minor Changes

- 1e82651: Introduces configuration to support the deployment of the RDO Token across Ethereum and Binance Smart Chain (BSC).
- c5b8e74: rename path to oUSDT route so that the symbol is consistent, USDT -> oUSDT

## 15.8.1

### Patch Changes

- 221f568: The GithubRegistry now bypasses the new archive downloading logic when running in a browser environment
- c5edccc: Add CHILL metadata.

## 15.8.0

### Minor Changes

- 9b5a470: add FUEL warp route

## 15.7.1

### Patch Changes

- 4b31a7f: Connects the solana chain to the rest of subtensor warp route

## 15.7.0

### Minor Changes

- 35bafb8: Update miraclechain logo and default ISMs.
- c9794df: Update default ISMs on solanamainnet, soon, svmbnb.
- 166a9d2: Deploy to neuratestnet, rometestnet. Remove suavetoliman from default testnets.
- d85abc6: update the existing getWarpRouteDeployConfigPath with new algorithm to propose and validate a warp route id
- 6fc272f: Add KYVE warp route deployment.

### Patch Changes

- e5cc51d: The GithubRegistry now downloads a zip archive of the registry files to avoid running into rate limits.

## 15.6.0

### Minor Changes

- 46ce802: Update hyperlane SDK to 13.0.0.

### Patch Changes

- f76d8f7: Add SOL/apechain-solanamainnet.
- f76d8f7: Add Fartcoin, PENGU, UFD.

## 15.5.0

### Minor Changes

- a9ca27a: Add Subtensor USDC configs

### Patch Changes

- 16d1e1e: Update to TGT warp route to Fireblocks owners

## 15.4.0

### Minor Changes

- ea62684: Updated mirai route deploy config to show current ownership setup
- 172087e: Add TGT warp configs

## 15.3.0

### Minor Changes

- d96e1ce: Add chain metadata for starknetsepolia, paradexsepolia.
- 5f22611: Deploy to new chains: ontology, miraclechain, kyve.
- fa91bbd: Added tUSD/eclipsemainnet-ethereum warp route

### Patch Changes

- 0166c65: Adding MIRAI warp route
- 02813bd: Update plumenetwork.xyz -> plume.org.
- 50c45bf: updated warp route deployment config files to match the on chain config

## 15.2.0

### Minor Changes

- 49080f4: added artifacts for the coti wbtc and eth routes

## 15.1.0

### Minor Changes

- d223f2a: Update eclipsemainnet ISM
- 4119b8d: Add Boop, PEPE and GG warp routes artifacts for apechain and arbitrum

## 15.0.0

### Major Changes

- 93f9850: May 6 testnet batch: nobletestnet, megaethtestnet, basecamptestnet, bepolia. Removes metadata for old berabartio + camptestnet. Update weavevm -> load.network branding.

### Minor Changes

- d56aa3f: Add svmbnb

### Patch Changes

- 987992a: Update eclipse block explorer URL

## 14.2.0

### Minor Changes

- 55b9c35: Add miracle chain

### Patch Changes

- a203c16: Remove ink connection for oUSDT

## 14.1.0

### Minor Changes

- e9f844c: Add explorer API keys to some (most popular) chains.

### Patch Changes

- 65b313a: Fix wfragJTO: add correct collateral.

## 14.0.0

### Major Changes

- 16d2a83: Standardized Warp Route configuration API by adding consistent addWarpRouteConfig method to IRegistry interface and removed method overload in FileSystemRegistry.

## 13.16.1

### Patch Changes

- 60cfef3: Adding wfragSOL and wfragJTO deploy artifacts.

## 13.16.0

### Minor Changes

- 9366912: Remove connections for ETH/arbitrum-base-ethereum-lumiaprism-polygon route
- 3206b17: Added the deployment data for the ES token

### Patch Changes

- 08ca361: add PAXG/arbitrum-ethereum
- aad4f25: Re-add oUSDT extension

## 13.15.0

### Minor Changes

- 86c5ee7: Add new chains: hashkey infinityVM ontology game7 fluence peaq

### Patch Changes

- 8669ded: Remove connections to and from sonic, bitlayer, ronin, mantle and linea for oUSDT route

## 13.14.2

### Patch Changes

- b559f9a: Change oUSDT staging symbol to oUSDTSTAGE

## 13.14.1

### Patch Changes

- d35bc84: oUSDT: Remove worldchain connection, add logoURI and coinGeckoId

## 13.14.0

### Minor Changes

- 57a874f: The registry code is restructured by moving filesystem components to a dedicated directory. ESLint restrictions added to prevent Node.js imports in browser components.
- 4c4d2e7: Extend oUSDT to new chains: ethereum, sonic, bitlayer, ronin, mantle, metis, linea, metal.
- 6257c9a: Remove bad or flaky rpcs from the registry and re-enable health checks for healthy chains
- ed210b2: add `nobletestnet` metadata and addresses to chains
- c34f9a0: Added `getWarpRouteDeployConfigPath` function to BaseRegistry
- b8b76d5: Add milkyway coingecko id

### Patch Changes

- 62a99e8: Transfer MILK ownership.
- b3e432c: Add explicit proxyAdmin.owner to USDC/ancient8-ethereum, USDT/eclipsemainnet-ethereum-solanamainnet, WBTC/eclipsemainnet-ethereum
- 0c74ff1: Update remoteRouter names to domainIds for zeronetwork USDC & USDT, and teasure SMOL

## 13.13.0

### Minor Changes

- 3774ce1: Deploy to auroratestnet. Add milkywaytestnet to default ISMs.

### Patch Changes

- cbfbf23: Fix `from` block from milkyway
- 4f572b8: Update to latest worldchain logo.
- 5ca6777: Update EZETH and EZETH stage with worldchain extension

## 13.12.0

### Minor Changes

- 39199c0: Add MILK/bsc-milkyway route.

## 13.11.0

### Minor Changes

- 1599da7: Add milkyway chain metadata and addresses.
- 86a9916: Update to hyperlane SDK 12.3.0.

## 13.10.0

### Minor Changes

- ccbed07: added milkywaytestnet chain deployment

### Patch Changes

- 1227be2: Update ZeroNetwork USDT owners, and remove extraneous ownerOverrides
- 8a88ab6: Updated `remoteRouters` in `-deploy.yaml` to reflect non-fully connected deployments and synchronised the `connections` property in `-config.yaml`.
- c958338: Add lumia Logo
- e080b2d: Update USDC zeronetwork owners
- 3eea825: Default ISM updates.
- f4e41f2: Adding wfragJTO and wfragSOL metadata.

## 13.9.0

### Minor Changes

- 79a90e0: Add ETH/arbitrum-base-ethereum-lumiaprism-optimism-polygon configs

## 13.8.0

### Minor Changes

- f738580: Remove mailbox configs from warp route deployments

### Patch Changes

- a72d34c: Extend LUMIA with arbitrum, avalanche, base, optimism, polygon

## 13.7.1

### Patch Changes

- 23259fd: Add logoURI for COTI USDC

## 13.7.0

### Minor Changes

- 18b9ed8: remove higly rate limited rpcs for arb, base, bsc, op and ethereum

## 13.6.0

### Minor Changes

- 4d2c28d: Added the USDC/coti-ethereum warp route
- 53c4667: Add production and staging warp route config for HYPER and stHYPER
- 17630ed: Add the SUPR configs and logo

### Patch Changes

- 10bb5bd: Revert "chore: fix configs with violations (#765)" due to mailbox removal
- 079da1c: add missing coingecko id to hyper tokens
- 0796402: Reorder BSC rpc urls

## 13.5.0

### Minor Changes

- b09f287: Add USDT/ethereum-lumia for Lumia Prisim
- d9520ae: Add USDC/ethereum-lumiaprism warp route artifacts

## 13.4.0

### Minor Changes

- 5fca08b: Update kyvetestnet protocol from cosmos to cosmosnative.

### Patch Changes

- 58b2338: Update polygon RPCs, removing default ankr one.
- a68c1e1: Update hyperevm configs to include explicit proxyAdmin to resolve check-deploy violations
- 8c18d62: Update modetestnet deployer.

## 13.3.0

### Minor Changes

- 0946efd: Update hyperlane SDK.

### Patch Changes

- cdd6a74: Remove routing between base and ethereum

## 13.2.0

### Minor Changes

- 6dd7494: added second soon wr deployment batch metadata
- f774fd3: Add PZETH deploy and PZETHSTAGE deploy and warp core config
- 4b7aa08: added registry artifacts for soon wr second batch

### Patch Changes

- cd66a33: Update oUSDT config to include ownerOverrides for collateralToken and collateralProxyadmin

## 13.1.0

### Minor Changes

- 5941065: Hot fix GithubRefistry CORS error

### Patch Changes

- aec938e: Rotate default ethereum RPC to llamarpc.

## 13.0.0

### Major Changes

- 5a83d04: Update to Hyperlane SDK 11.0.0, which includes support for the new "cosmosnative" ProtocolType.

### Minor Changes

- 0067c33: Enroll kyvetestnet on default ISMs.
- c15dab3: Update default ISMs for March 31st chain deploy batch.

## 12.2.0

### Minor Changes

- 48ea375: add `kyvetestnet` metadata to chains
- 9357948: add ai16z, WIF, ELIZA, MEW, Pnut soon tokens
- 2251c09: add `kyvetestnet` addresses to chains

### Patch Changes

- 9266157: Update Superseed ownership

## 12.1.0

### Minor Changes

- 4d162ad: Rename staging USDC route with proper symbol

## 12.0.0

### Major Changes

- d11c317: Deploy to cotitestnet. Remove existing deployment and redeploy on plumetestnet2 and modetestnet.

### Minor Changes

- 432e8ba: Deploy to coti, deepbrainchain, nibiru, opbnb, reactive.

## 11.4.0

### Minor Changes

- dd0fd9f: Add SPICE warp route config

## 11.3.1

### Patch Changes

- f1a019c: Remove connection to worldchain in oUSDT deployment

## 11.3.0

### Minor Changes

- 3f20f57: Added token metadata for first batch of soon depl
- b7183d4: Adding SPICE metadata.
- 812f349: Change oUSDT tokens standard from XERC20 to VSXERC20 and remove ink connection

## 11.2.0

### Minor Changes

- 263494c: updated the CDX route to add the sophon extension
- ea5247e: Update default ISMs with new validators for infinityvm, plume, fuse.
- bf65725: Extending cbBTC with Base.
- 9bd7090: Add coingeckoIDs for a set of warp route configs
- 37a6493: Updated the ubtc route to include the soneium extension
- 6346eb9: Add Superseed ext to base, arbitrum, optimism, solana, ink for USDC

### Patch Changes

- 1eb8c79: Set forma IGP to 0x0.

## 11.1.0

### Minor Changes

- 6aa6d64: Remove totalSupply from warp route deployments

## 11.0.0

### Major Changes

- 987918c: Update to latest major hyperlane SDK v9.0.0. Includes support for "starknet" ProtocolType.

### Minor Changes

- 243040f: Add authToken parameter to getRegistry function
- 4abd4ec: feat: authenticated github registry
- ae39e7b: Add oUSDT coingeckoId

## 10.15.0

### Minor Changes

- 0ccd510: Deploy to infinityvm, plume.
- 044a7dd: Add Turtle warp routes config

### Patch Changes

- e9427b2: Update GPS to latest deployment to fix totalSupply

## 10.14.0

### Minor Changes

- 14e800b: Add warp deployments artifacts for enzoBTC/bsc-hyperevm and stBTC/bsc-hyperevm

### Patch Changes

- 176ece4: Remove Lorenzo routes default ISM config

## 10.13.0

### Minor Changes

- 0e6f08e: Add GPS configs

### Patch Changes

- 554b99d: oUSDT warp route artifacts

## 10.12.0

### Minor Changes

- 961012e: Update GithubRegistry to be able to parse branch from URI.
- 5234258: Refactor the getRegistry function to use an object parameter

## 10.11.1

### Patch Changes

- 679bff6: Add missing ETH/base-ethereum-lumiaprism deploy config

## 10.11.0

### Minor Changes

- 5cca0bb: Deploy to new testnets: carrchaintestnet, somniatestnet, infinityvmmonza.
- c478f87: Add ETH/base-ethereum-lumiaprism warp route deployment
- 10d02e5: Add file path string validation
- beb15a6: adds taraxa mainnet support

## 10.10.0

### Minor Changes

- c093d06: Add `branch` to getRegistry to allow reading of specific commit/branches. Also up the SDK version

## 10.9.0

### Minor Changes

- 6031ff9: Add getRegistry function

### Patch Changes

- dedd673: Update REZ logo

## 10.8.1

### Patch Changes

- 967fb84: Reverts PR #643 due to not exporting to index-fs.ts

## 10.8.0

### Minor Changes

- b71797b: Add REZ configs
- cfba620: Add getRegistry function

## 10.7.0

### Minor Changes

- 1bb7961: Add oUSDT warp routes config

## 10.6.0

### Minor Changes

- 0ceadb5: Add oUSDT logo

## 10.5.0

### Minor Changes

- 8f7b03a: Fix sSOL/solanamainnet-sonicsvm collateralAddressOrDenom

## 10.4.0

### Minor Changes

- d984e81: Added mint token warp route artifacts
- 4f8a60d: Add sonicSOL and lrtsSOL config, update sonicSOL logo
- fdf4cef: add mint token route metadata
- 7d6ce89: Add sonicSOL and lrtsSOL metadata

## 10.3.0

### Minor Changes

- 6b878f6: Add safe tx service urls for lisk, worldchain, superseed, soneium and unichain
- fd5d055: Add pumpBTC/ethereum-unichain warp route deployment
- a28c0fb: add logoURI to pumpBTCuni/ethereum-unichain deployment

## 10.2.0

### Minor Changes

- 9b1aae1: Update default ISMs for Feb 17 batch enrollment. Update safe tx API URLs for fraxtal and hyperevm. Update default RPCs for subtensor.

### Patch Changes

- 2c1cae3: Deployed CCIP Hook/ISMs

## 10.1.0

### Minor Changes

- d474b7f: Add SOL/hyperevm-solanamainnet

## 10.0.0

### Major Changes

- a1758ee: Remove wanchaintestnet. Add hyperevm.

### Minor Changes

- 61ebec2: Deploy to bouncebit, arcadia, ronin, sophon, story, subtensor.
- be10c5b: Add Ethereum<>HyperEVM warp routes for ETH, WBTC, USDT

### Patch Changes

- 3bac225: Add gnosis safe URL for sophon.

## 9.7.0

### Minor Changes

- f7d238e: Deploy CDX/base-solanamainnet
- 57be335: Add FORM warp route ethereum<>form
- cc87e1e: Add CDX logo and metadata

## 9.6.0

### Minor Changes

- 7682689: Add drpc fallback rpc to ethereum metadata.

### Patch Changes

- fd41924: Revert husky.

## 9.5.0

### Minor Changes

- 04e3605: Add precommit to check for secrets using gitleaks
- 983c3e5: Add Sapphire Testnet

### Patch Changes

- 03d0217: Update EZETSTAGE unichain owner to safe

## 9.4.0

### Minor Changes

- 30ca799: Add EZETH and EZETHSTAGE with unichain and bercachain
- 7718583: Deploy to monadtestnet, weavevmtestnet.

### Patch Changes

- 3f304ec: Update explorers for unichain and worldchain.

## 9.3.0

### Minor Changes

- 0496f9d: added ES token metadata
- 657c7fa: Deploy to subtensortestnet.
- 64eae96: Add EZETHSTAGE config and artifact

### Patch Changes

- 208e223: Update ART coinGeckoId

## 9.2.0

### Minor Changes

- 3141571: Enroll berachain on default ISMs.

## 9.1.0

### Minor Changes

- c4e5717: Enroll new chain validators on default ISMs. Update gnosis safe transaction service urls on treasure, zksync, abstract, and zklink.
- 7dd7ac2: Add EZETHSTAGE config to be used for EZETH staging
- 7889556: Deploy to berachain.

## 9.0.0

### Major Changes

- d9fe44a: Modifies LUMIA warp route, moving to new lumiaprism router instead of old lumia one

## 8.0.0

### Major Changes

- 8b0e4de: Remove separate warp route address yaml files and consolidate addresses into config files
- 5234cde: Remove more addresses-yaml files

### Minor Changes

- 0659f91: Update OP mainnet logo
- 5e76a6b: Add SMOL config and metadata
- 46eadc4: Add SMOL deploy config
- 427974d: Add sSOL, USDStar, USDC, USDT, and SONIC bridged between Solana and Sonic. Rename USD\* -> USDStar.
- 7e3e72f: Deploy to chronicleyellowstone. Add subtensortestnet metadata.
- 63363b7: Add solanamainnet to SMOL warp route config
- 6d23642: Add logo for SMOL

## 7.4.0

### Minor Changes

- 9649368: Add metadata.json and logos for sSOL, USD\*, and SONIC
- c5ca52b: Addng chronicleyellowstone chain metadata

### Patch Changes

- f8903b4: Update configs according to https://github.com/hyperlane-xyz/hyperlane-monorepo/pull/5316, which moves ownerOverride to its own proxyAdmin. Reverts removal of ownerOverride for some routes.

## 7.3.0

### Minor Changes

- 83cd45d: Add gnosisSafeTransactionServiceUrl for zksync-stack mainnets.

### Patch Changes

- b7b0034: Removes ownerOverrides for CBBTC, ETH (viction), PumpBTC (Sei)

## 7.2.2

### Patch Changes

- 2459730: Update TRUMP, CBBTC, LUMIA, USDC (zeronetwork), USDC (zeronetwork) warp configs with the latest changes from Infra Checker

## 7.2.1

### Patch Changes

- 4b5d60f: Update toYamlString to not use aliasDuplicateObjects due to alias errors.

## 7.2.0

### Minor Changes

- 528011e: Deploy Sonic SVM
- a589dad: Add warp deploy configs reader functions `getWarpDeployConfigs()` and `getWarpDeployConfig()` within Partial, Github, Filesystem, Merged Registries. Refactor duplicate logic with existing warpRoute functions
- 944f99c: Deploy to abstract, glue, matchain, unitzero.
- 8d3f1e4: adds LOGX EVM - SVM route

## 7.1.0

### Minor Changes

- d3a6517: Add `addWarpRouteConfig()` to allow writing of warp deploy configs into the existing `deployments/warp_configs` dir
- d3a6517: Add existing warp deploy configs generated by infra Getters

## 7.0.0

### Major Changes

- 2b3f78f: Replace old TONY with the new TONY deploy

## 6.20.0

### Minor Changes

- 4cb64c5: Update Stride fees

## 6.19.1

### Patch Changes

- 80023dd: Add OP extension and Trumpchain warp route

## 6.19.0

### Minor Changes

- 0797d4d: Deploy to flametestnet, sonicblaze.
- 3334558: Deploy to trumpchain.

### Patch Changes

- fb0fcd6: feat: Add more chains to TRUMP

## 6.18.0

### Minor Changes

- b3d0a00: Add param of `AddWarpRouteOptions` to `addWarpRoute` methods

### Patch Changes

- a5145e0: Add TRUMP-base-solanamainnet

## 6.17.0

### Minor Changes

- 28b8d3e: Add ART/artela-base-solanamainnet artifacts

## 6.16.0

### Minor Changes

- e95e1d6: Add TONY metadata and logo
- 1a9cc25: Add TONY artifacts

## 6.15.0

### Minor Changes

- 4da27b6: Add Artela/Base USDC and WETH warp route artifacts
- 9d7868f: Add sonicsvmtestnet, add solanatestnet addresses

### Patch Changes

- 195c073: add missing coingecko id to form usdt and usdc routes
- be18353: Add SuperSeed FiatToken warp route

## 6.14.0

### Minor Changes

- 58e4ea1: Deploy to new chains: artela, guru, hemi, nero, xpla.
- 52f72b3: added the ethereum form usdt warp route
- 9872274: Add Artela metadata and logo

### Patch Changes

- eabe2dc: Enroll new chains: artela, guru, hemi, nero, torus, xpla.
- 53cf28e: Update soneium block explorer.

## 6.13.0

### Minor Changes

- 9491843: Add rstETH/ethereum-zircuit Warp Route
- 08a37ba: Add SOL and Bonk warp routes to Soon, update Solana ISM
- 690e049: add new form warp routes for GAME WBTC aixBT and wstETH

### Patch Changes

- c04a948: Add PNDR/bsc-ethereum-lumiaprism logoURI field"

## 6.12.0

### Minor Changes

- 243f404: add the USDT warp route from ethereum to superseed
- 9a11b8b: Add SOON chain, add Bonk logo and metadata, make warp deploys without a config a warning
- c8234fd: Deploy to torus.
- 68bd1b1: add OP warp route to connect optimism and superseed

### Patch Changes

- 62ccc4d: Add ethereum-ink USDC artifacts
- 25dc7ff: update injective rpc URL
- 33bc5bb: Add JC to Base and Zero
- b5b1276: Add Miggles to Zero Network
- 7c652c3: Add Brett artifacts

## 6.11.0

### Minor Changes

- a7e6702: feat: add solo testnet
- 36b4c5f: Add workflow to validate and optimize SVGs, update SVGs with optimized version
- f9699c4: Deploy PNDR warp route

### Patch Changes

- 23186f9: Warp Routes: add logoURI for tokens that did not have it and rename chain names that were not sorted alphabetically
  Chains: Add missing deployer field
- fac1e34: Improve CI workflow by separating concerns
- 69f3abb: Upgrade yarn to 4.5.1

## 6.10.0

### Minor Changes

- d93024c: add jitoSOL and kySOL warp route configs

### Patch Changes

- 63930a4: Update ink mainnet RPC and more scroll RPCs.

## 6.9.1

### Patch Changes

- 35f11e1: updated usdc appchain base route addresses

## 6.9.0

### Minor Changes

- 7c44de7: Added echos chain and INTERN warp route

### Patch Changes

- a320c1c: Enroll Dec 13 batch of chains on default ISMs.

## 6.8.0

### Minor Changes

- d3e1e71: Deploy to new chains: arthera, aurora, conflux, conwai, corn, evmos, form, ink, rivalz, soneium, sonic, telos.
- 65d30cb: added usdc route appchain->base and ubtc route boba->bsquared->swell

## 6.7.0

### Minor Changes

- bde63f7: Adding MAGIC/arbitrum-treasure warp deployment artefacts
- 0c4f8e0: Add Vana <> Ethereum ETH warp route
- 01f2271: Add VANA warp route between Ethereum and Vana
- b3c93e2: Add RE7LRT deployment

### Patch Changes

- 995e745: add jitoSOL and kySOL metadta and logo
- 9d6a3bb: Enroll appchain, treasure, zklink on default ISMs.
- 3aeee15: Deployed pumpBTC route ethereum<>sei

## 6.6.0

### Minor Changes

- 75e91df: Add Swell to PZETH warp route
- 75e91df: Add Swell to EZETH warp route

## 6.5.1

### Patch Changes

- a852cb9: Full rebuild of metadata.yaml.

## 6.5.0

### Minor Changes

- 61de602: Add Swell to PZETH warp route
- 61de602: Add usdc and usdt swell

## 6.4.0

### Minor Changes

- 826a73e: Adding Argochain Testnet to the Official Hyperlane Github Registry
- 3c7d40a: feat: add mitosis testnet
- 63c6477: add opengradient testnet
- c25ff9a: add Linea Sepolia Testnet and gnosis chiado testnet
- ea15712: Added LINEA mainnet route for DAI, accessible from Arbitrum, BSC, Polygon
- c07c6cf: add prom network routes for PROM, USDT and USDC
- 4c085f6: Add inclusive layer testnet

### Patch Changes

- 538e714: Use correct apxETH logo

## 6.3.0

### Minor Changes

- c7891cd: Deploy to appchain, treasure, zklink. Add `gnosisSafeTransactionServiceUrl` for `swell`.
- 98b8950: feat: add reactive kopli chain
- 7b1601f: Add OORT Warp routes
- 1591e4a: Deploy new core chains: swell, lumiaprism.
- b044eca: feat: add DeepBrainChain testnet

### Patch Changes

- 7fb8d51: Update default ISMs for Nov 21 chain deploy batch.
- e2cc33e: removed the usdc route to zeronetwork that did not include lisk mainnet

## 6.2.0

### Minor Changes

- 773fedb: feat: add aurora testnet
- aa0abe3: add cbBTC,USDC,USDT adn ETH warp routes on zero
- 069afd6: Add USDC Endurance <> Arbitrum <> Base deployment
- d50740e: update the zeronetwork eth warp route to add lisk network and replace usdc route with new one
- 9870896: Add coinGeckoId to a bunch of new warp routes, set Endurance USDC token to EvmHypCollateral
- fa13e99: Deploy to B² Network ("bsquared").
- 3cd1c7d: Deploy new core chains: boba, duckchain, superseed, unichain, vana.
- 385b839: Add apxETH and ezSOL deploys to Eclipse
- b76c898: Added cbBTC between Ethereum and Flowmainnet
- ae7df1b: Add apxETH and ezSOL logos & metadata
- a5e34c8: feat: add Moonriver, Metal L2 Testnet
- f897db2: Add wbtc, bsc, pol, usdb for zeronetwork
- 8201350: Add coinGeckoIds for more warp routes
- 0dbee4c: removed usdt on bsc for usdt route for zeronetwork

## 6.1.0

### Minor Changes

- 14cd80b: Update default ISMs on core Abacus Works chains for Nov 8 batch. Update gnosisSafeTransactionServiceUrl for blast, linea and zeronetwork.
- a797d72: Redeploy to alephzeroevmmainnet, chilizmainnet, flowmainnet, immutablezkevmmainnet, metal, polynomialfi, rarichain, rootstockmainnet, superpositionmainnet. Deploy to flame, prom.
- 10fdae0: Add coinGeckoId to collateralized warp routes deployed by Abacus Works, update to SDK 7.0.0
- f124f9a: Add sepolia to alfajores warp route
- d71eb5f: Deploy to abstracttestnet, treasuretopaz.
- 0a0707c: Add cosmoshub chain definition
  Update mintscan api urls

### Patch Changes

- 3e366ea: Add coinGeckoId for ORCA collateral
- e70f527: Specify coinGeckoId for Solana warp route under collateral

## 6.0.0

### Major Changes

- b4a2bb2: Metadata migration for sept26 abacus works chains. Enforce domainId is within uint32 range.

### Minor Changes

- 4e52093: Deploy to alephzeroevmtestnet and inksepolia, redeploy to arcadiatestnet.

## 5.1.0

### Minor Changes

- 8dfc4c0: Update default ISMs on core Abacus Works chains

### Patch Changes

- 6ce62e9: Add weETHs logo and metadata
- 0921b6d: Add missing domainId for moonbase testnet
- 094e425: Fix misnamed warp routes
- 8ca7431: Add weETHs deploy config and addresses

## 5.0.1

### Patch Changes

- b8850ac: Eclipse warp route fixes
- 01506ea: Fix unit test flake timeout

## 5.0.0

### Major Changes

- cc457fb: Remove previous chain deploy addresses

### Minor Changes

- 716c10f: fix: worldchain RPC fix since its invalid
- e966856: add support for zksync testnet and sophon testnet
- 06f0026: Add token metadatas for ORCA, WBTC, USDT
- f4809d9: Add chain metadata for apechain, gravity, harmony, kaia, morph, snaxchain, zeronetwork, zksync. Update deployer details for chains not being deployed to.
- d6aaeae: feat: add Story Odyssey testnet
- 3af6f03: Add eclipse batch #2 warp artifacts
- 302be48: Deploy to apechain,arbitrumnova,b3,fantom,gravity,harmony,kaia,morph,orderly,snaxchain,zeronetwork,zksync. Add deployer info to morph metadata.

### Patch Changes

- 13ef3e3: Update teth synthetic logo

## 4.11.1

### Patch Changes

- c7d9a40: Add TIA token for IGP support in UI

## 4.11.0

### Minor Changes

- 5b4334a: Update hyperlane SDK version + leverage `finalized` block param for selected chains: astar, bsc, chiliz, moonbeam, polygon, shibarium, and tangle.
- 664ed0a: add Superseed sepolia testnet
- 686065a: add Manta Pacific Sepolia Testnet
- 76e4aab: replace arbitrum-cheesechain usdc route
- 6d61a4a: Add token metadata for TIA and stTIA
- 7645008: - added smartbch chain
- 5e020e7: Add amphrETH warp route
- 38e5c37: feat: add opBNB Testnet
- c94bfc1: feat: add humanity protocol
- c3d00a5: feat: add Canto Testnet, Fraxtal Testnet, Lisk Sepolia Testnet
- bf522c3: add Blast Sepolia Testnet
- d006d5c: feat: add Boba BNB
- 59bb360: add Harmony testnet
- 3888f6d: Update name and information of Euphoria Testnet
- 69e214b: feat: add Boba Eth Mainnet
- 07eaad9: feat: add Boba BNB Testnet

### Patch Changes

- 65b3c54: Revert chiliz reorg period back to 9
- b21b785: chore(deps): bump secp256k1 from 4.0.3 to 4.0.4
- dee5818: Add cosmos chain addresses
- 1866626: Adds the Abacus Works owned IGP for Stride
- c3e81c3: Added TIA and stTIA deployed on Eclipse and Stride
- c2cdaaf: Redeploy amphrETH route

## 4.10.0

### Minor Changes

- e7c13b4: Export createWarpRouteConfigId function
- cc9f11f: Add blockworkstestnet metadata

### Patch Changes

- c04d52f: Fix inevm fallbackRoutingHook address
- 3a534a6: Update default ISMs with newly enrolled chains & validators

## 4.9.0

### Minor Changes

- 2ff303e: feat: add Zora Testnet
  feat: add Canto Mainnet
- 8acf720: add lumia warp route
- 46fd86a: feat: add Story Testnet

## 4.8.1

### Patch Changes

- 4c8a8ea: Update ezEth name for Sei to redEth

## 4.8.0

### Minor Changes

- 7d27647: Add Sei Token information to Renzo Warp Route config
- 8583d08: Update technicalStack and reorgPeriod for core Abacus Works mainnet chains
- 4f390e0: feat: add Mode Testnet
- 44d1e91: add Meter testnet
- 9d22284: feat: add Koi chain Testnet
  feat: add Mantle Sepolia
- cb1b0f3: Add base and op warp routes for USDC, DOG, and TOBY
- 3b9f67a: Deploy to odysseytestnet
- 3cd5d81: Add deployments for mainnets: flow, metall2, polynomial
- e3330d5: Add deployments for testnets: arcadiatestnet, sonictestnet, unichaintestnet

### Patch Changes

- 6a3e1c1: Add deployer names for sonic/arcadia/unichain testnets
- 35ae586: Update Fetascan explorer TLD

## 4.7.0

### Minor Changes

- 16d8ecd: add Wanchain testnet
- 37ffc66: Add deUSD warp route
- 8e9a20a: add opBNB Mainnet
- bbc830c: feat: add Fantom Opera
- a40f086: add Taiko Hekla testnet
- 644321a: Add Renzo deploy artifacts

### Patch Changes

- ac69560: Update connextsepolia metadata
- 8afda06: Update chiliz RPCs
- c2b72b2: Add maxPriorityFeePerGas override for chiliz
- 315e8cf: Updating the hyperliquid testnet explorer URL and ISM addresses after enabling `hyperliquidevmetestnet`.

## 4.6.0

### Minor Changes

- 14268ea: Add pzETH between ethereum and zircuit

### Patch Changes

- aac55d5: Remove gasLimit override for rootstock and roostocktestnet

## 4.5.0

### Minor Changes

- 74163f5: Register information of Euphoria Testnet and add testing token
- 69b496b: Add metadata for u2u nebulas testnet
- 8c8cc0d: Add deployments for chains: immutablezkevm, rari, rootstock, alephzeroevm, chiliz, lumia, and superposition
- e7e1f2d: Adding KalyChain mainnet

### Patch Changes

- 181c3bd: Update alfajores logo
- 2d48627: Update xai logo
- a82d5d5: Add Moonbase Testnet

## 4.4.1

### Patch Changes

- 2f4ca2f: Set deployer names for known AW testnets

## 4.4.0

### Minor Changes

- bab634d: Deploy to berabartio hyperliquidevmtestnet citreatestnet camptestnet formtestnet soneiumtestnet suavetoliman

### Patch Changes

- 3df435f: Update plumetestnet logo
- d7dc44d: Add gasCurrencyCoinGeckoId for AW testnets
- d139fd1: Change `displayName` for Aleph Zero EVM
- 234d74c: Update solana explorer to solscan
- a87a555: Update default ISMs on testnet

## 4.3.6

### Patch Changes

- 0d56f2a: Update ethereum / eclipse tETH warp config and addresses

## 4.3.5

### Patch Changes

- be597b0: Update Solana/Eclipse/Ethereum USDC warp route addresses

## 4.3.4

### Patch Changes

- d93560a: Update eclipse logo
- 8a7811d: Update cheesechain type to EvmHypOwnerCollateral
- d057c3b: update sol/eclipse warp route addresses

## 4.3.3

### Patch Changes

- d1ff6d4: Add missing logoURI values to warp configs

## 4.3.2

### Patch Changes

- 0e4d875: Fix logo url in tETH warp config

## 4.3.1

### Patch Changes

- 75cdf82: Fixes missing collateral address from TETH warp route

## 4.3.0

### Minor Changes

- 77a04c0: Add tETH synthetic token metadata
- c700c09: Add WIF warp route artifacts
- b9b8b61: Add Turbo Eth warp route artifacts
- 9b9b07c: Add WIF token metadata

### Patch Changes

- 2e82f99: Fix everclear explorer URLs

## 4.2.0

### Minor Changes

- cee6f8c: Update pulsechain metadata

### Patch Changes

- b4bc397: Transfer ownership on everclear and oortmainnet to ICAs
- 6a324fb: Adds missing collateral addresses to eclipse warp routes
- 6a324fb: Add mailbox addresses to the chain metadata of SVM chains to get the warp UI working

## 4.1.1

### Patch Changes

- ebb3a77: Add eclipse mainnet block explorer

## 4.1.0

### Minor Changes

- b24c14d: Add tangletestnet deployment addresses
- 7ccdd62: Add piccadilly testnet chain
- 8e93ecb: Deploy to oort mainnet
- 9b1bb59: Adds Solanamainnet and Eclipsemainnet core deployment addresses
- 7512eac: Deploy to everclear
- dfd6f66: Enroll new chains and validators to default ISMs
- 912fce6: Add Eclipse warp route artifacts (USDC and SOL)

### Patch Changes

- 4de3ccf: Update Celo chain logo

## 4.0.0

### Major Changes

- d92f8be: Remove chiado and proteustestnet, as they are not currently AW-supported.

### Minor Changes

- 9ab1370: Add proxyUrl and function to generate it
- 66124ea: Add NeoX T4 testnet chain
- d9a46f9: Add Henez testnet config
- 33a13d3: Add Eclipse USDC token metadata

### Patch Changes

- 1d43e33: Update scroll reorg period
- 7fb63da: Change Polygon native token from MATIC to POL
- af9b94b: Update Moonbeam logo
- c4b28b2: Deploy ICAs to all AW mainnets
- 8753a2a: Add index.from for heneztestnet, fixing schema validation

## 3.0.0

### Major Changes

- 93dc4c0: Remove CoreChains enum and metadata maps
- a7ffbaa: Add `mainnet` suffix to solana and eclipse

### Minor Changes

- 88367b3: Add Molten network
- 084db3d: Added stake weighted multisigism factory addresses
- 8b5b0a4: Deploy core contracts to astar astarzkevm bitlayer coredao dogechain flare molten shibarium
- 5502be8: Add new renzo warp deployment config and addresses that include zircuit
- a000b2a: Enroll worldchain, xlayer, cheesechain, zircuit validators to default ISMs
- d1dcf32: Enroll new validators for cyber degenchain kroma lisk lukso merlin metis mint proofofplay real sanko tangle xai taiko
- 17926af: add rootstock mainnet
- 488c6eb: Add new renzo warp config and addresses
- 3f260fa: Rename fhenix to fhenixtestnet, and update some native token names.
- a4076ee: Add metadata for alephzero, arbitrumova, astar, astarzkevm, b3, bitlayer, carbon, clique, confluxespace, coredao, cronos, cronoszkevm, dogechain, ebi, filecoin, flare, fractalconfluence, funki, ham, kava, ngmi, orderly, polynomial, pulsechain, rari, ronin, saakuru, shibarium, tenet
- 262b5d3: Add Berachain bArtio config
- 96c6ed7: Added Stride to Ethereum stTIA warp route
- 06faae6: Update zircuit safe tx url
- dd206c3: Add cheesechain USDC Collateral Vault warp route
- 43866ce: Add Rootstock testnet chain
- b552ee4: Update zircuit explorer metadata
- e356395: Add forma mainnet addresses.
- b661127: Add Eclipse SOL token metadata
- f50d153: Add stride testnet
- 78b26eb: Fix TIA-mantapacific-neutron warp config by removing reference to the TIA arbitrum neutron HypCollateral router

### Patch Changes

- 492b545: Changed Polygon confirmations 200 -> 3
- 59c02da: Reduce Ethereum confirmations wait
- c5402da: Update core testnets to match AW infra
- e005548: Update pulsechain metadata
- 4176768: Replace Molten logo with real SVG
- 7a12c35: Replace broken arbitrum sepolia RPC
- f642dfe: Added an archive node RPC for Neutron

## 2.5.0

### Minor Changes

- a3d5c02: Add missing coingecko ID for Abacus Works chains
- 29f4901: Support xERC20 in getWarpAddressKey, add renzo warp deployment addresses
- bc4b989: Deploy to arbitrumsepolia, basesepolia, ecotestnet, optimismsepolia, polygonamoy
- 531d7c3: Deploy to zircuit
- baba8f1: Add metadata for celodango, cyber, degenchain, immutablezkevm, kinto, kroma, lisk, merlin, metis, mint, opsepolia, plumetestnet, polygonamoy, proofofplay, real, sanko, xai, zircuit
- cf3b629: Deploy to cyber degenchain kroma lisk lukso merlin metis mint proofofplay real sanko tangle xai
- d764fd5: Add Eclipse
- 883d75f: Add testRecipient for merlin

### Patch Changes

- d9fea91: Added the Safe transaction service URL for sepolia
- 7e652ef: New ICA deployments for core EVM chains
- 65ef674: Add backup RPCs for some EVM chains
- d9fea91: Replace a testnet Zetachain URL from the mainnet metadata
- 7233d73: Add Galadriel devnet

## 2.4.0

### Minor Changes

- 9add749: Add Connext Sepolia chain
- 10394fd: Add Endurance chain
- 574d998: Add cheesechain
  Add worldchain
  Add xlayer
- 6e8f406: Add DODOchain Testnet chain
- 07ebc9c: Deploy to connextsepolia + superpositiontestnet
- 0a59848: add Mint Sepolia Testnet
- 884f3ea: Add Superposition Testnet
- 7c6bfef: Deploy to endurance, fusemainnet, zoramainnet
- d1bb3b7: Add Fhenix Testnet chain

### Patch Changes

- 6670f82: Updated Fraxtal Safe transaction service URL
- 0f09484: Fix Redstone Safe transaction service URL
- 6ae344e: Add "updated" Renzo warp route including Fraxtal

## 2.3.0

### Minor Changes

- 860a47f: Add combined chain address and metadata files
- b49e5f8: Add LUKSO and LUKSO testnet chains
- e38ce13: Added core deployment for `arthera` mainnet and LESS warp route between `arthera`-`celo`
- 979cede: Update to @hyperlane/sdk 4.1.0 and add deployer details for each chain

### Patch Changes

- 8f71149: Sort entries in YAML as required by CI

## 2.2.1

### Patch Changes

- fd10d86: Increase `confirmations` on mantle from 1 to 3

## 2.2.0

### Minor Changes

- b6e2136: Add core deployment for Fuse chain
- 145f085: Adding config for Zora chain to registry
- a9403b0: Added core deployment for arthera testnet
- fef0561: Add Base Sepolia chain
- 0f636ee: Add metadata for BOB, Mantle and Taiko

### Patch Changes

- 414fc5b: Mark Aribtrum Sepolia as testnet

## 2.1.1

### Patch Changes

- d712147: Add `gnosisSafeTransactionServiceUrl` for `blast` and `mode` networks
- e03890d: Added core deployment for arbitrum sepolia
- 499ffe7: Fix bug with GithubRegistry file fetching

## 2.1.0

### Minor Changes

- a484456: Add Osmosis metadata

### Patch Changes

- 750c136: Add blast to CoreChain enum
- 594b14e: Fixes for some neutron warp route configs
- e89a6d3: Add metadata and addresses for fraxtal, linea and sei.
  Update addresses after adding support for osmosis remote.

## 2.0.1

### Patch Changes

- 0984dc1: Rename Polygon native token to Matic
- ab47121: Add missing neutron token definitions to warp route configs
- e2c9d3c: Remove broken TIA Stride warp route

## 2.0.0

### Major Changes

- 05815a7: Add support for reading warp route configs from registries
  Add getURI method to registry classes

### Minor Changes

- 296ef58: Add token logos

### Patch Changes

- 725c795: Added Stride chain
- 23138d8: Add more arbitrum rpcUrls
- 23138d8: Added mantapacific gnosisSafeTransactionServiceUrl
- 984dc5d: Add black border to Blast logo.svg

## 1.3.0

### Minor Changes

- 1b7c0f5: Add PartialRegistry class
  Add merge() method to IRegistry
- 4db8e36: Rename LocalRegistry to FileSystemRegistry
- ab3dbb0: Add MergedRegistry class

### Patch Changes

- 2e990b1: Added Zetachain & Redstone addresses & metadata; minor changes to addresses and metadata following a deploy

## 1.2.0

### Minor Changes

- 3d8a8d0: Added holesky chain metadata and core artifacts

## 1.1.2

### Patch Changes

- 46b136f: Add getChainLogoUri method and improve caching

## 1.1.1

### Patch Changes

- 0d3d6ea: Add Holesky AVS deployment addresses

## 1.1.0

### Minor Changes

- fb7bc0c: Update to SDK 3.1.1

## 1.0.7

### Patch Changes

- 0001d30: Improve GithubRegistry parallelization
- 8cbdff9: Warp Route add support
- 166fca4: Added Blast and Mode addresses & metadata

## 1.0.6

### Patch Changes

- 049a67f: Fix chain file regex and add tests

## 1.0.5

### Patch Changes

- 57c5310: Fix regex for identifying chains and mark proteustestnet as a testnet

## 1.0.4

### Patch Changes

- dc688ea: Create LocalRegistry class
- 551ce32: Add ancient8 metadata and USDC warp route
- d9989d5: Implement methods to adding/removing chains to a LocalRegistry

## 1.0.3

### Patch Changes

- 034a9c0: Create Registry utility classes

## 1.0.2

### Patch Changes

- e96c12a: Improve types for chain metadata exports

## 1.0.1

### Patch Changes

- 928bc0b: Initial release
