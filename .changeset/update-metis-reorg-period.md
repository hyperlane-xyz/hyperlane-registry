---
'@hyperlane-xyz/registry': patch
---

the metis reorgPeriod was increased from 5 to 15 blocks (~75s depth) to tolerate near-head sequencer-pool reorgs that previously crossed the scraper's published history and halted indexing.
