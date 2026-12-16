---
'@hyperlane-xyz/registry': patch
---

Three permanently-undeliverable messages to ethereum were added to the mainnet relayer runtime denylist. Two ICA reveals (0xe08ac94245e6044c36de5870551ca786aa71ac1600dd776ccb078f019cf6d451, 0xd43e37656755df02a35407e8cca6b38055affffba6b1044639184fced5c33bfc) revert with InsufficientBalance for USDC because the interchain account no longer holds the USDC it must send (swept), and one USDC transfer (0xcd80187aad80778fdc5fd13680f1512aa68ddbe9de155f350b794f4403a2bd64) reverts with "Blacklistable: account is blacklisted" from Circle's USDC blacklist.
