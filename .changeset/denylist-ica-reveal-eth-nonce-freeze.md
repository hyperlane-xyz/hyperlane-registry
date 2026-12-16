---
'@hyperlane-xyz/registry': patch
---

A permanently-undeliverable ICA v2 reveal message (0xc01b5724cd64103ca7e70246575560fde94a345fb5c345cce8001d366364ea78) to ethereum was added to the mainnet relayer runtime denylist. Its process() call reverts, so the Lander built an un-includable transaction whose escalated max fee exceeded the relayer signer's balance, freezing the ethereum signer's nonce and stalling all mainnet3 ethereum relaying.
