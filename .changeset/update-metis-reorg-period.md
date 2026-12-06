---
'@hyperlane-xyz/registry': patch
---

the metis reorgPeriod was increased from 5 to 50 blocks (~250s depth) to tolerate near-head sequencer-pool reorgs that previously crossed the scraper's published history and halted indexing.
