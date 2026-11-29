---
'@hyperlane-xyz/registry': patch
---

the ETH/viction synthetic router ISM was set to a defaultFallbackRoutingIsm that routes robinhood-origin messages through robinhood's default message-id multisig and falls back to the viction mailbox default ISM for all other origins, restoring delivery of robinhood→viction messages
