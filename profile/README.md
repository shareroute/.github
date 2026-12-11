# ShareRoute

**Buy exact stock shares on Base at a price you cap against Chainlink NAV.**

Coinbase tokenized stocks trade around the clock on Base, but one token is not always one share. Each carries a live corporate-action multiplier (SNDKc is 8.0, NVDAc 1.000538), and liquidity is split across several Aerodrome Slipstream pools. ShareRoute turns "spend this much USDC on this stock, never more than this far above NAV" into a single transaction and tells you what you received in real shares.

### What one swap enforces onchain

- A price ceiling before the swap: your basis limit against Chainlink total-return NAV becomes the pool's price limit.
- The same ceiling after the swap, on the realized price with fees.
- A floor measured in shares, using the multiplier read from the token in the same transaction.
- Standing orders: resting USDC that anyone can fill once a pool reaches your basis, for a tip capped at 50 bps.

### Evidence

- 40 Foundry tests, including fork tests against Base mainnet that buy $5 of all 13 deep markets and refuse a swap priced past the cap.
- At block 68716518: 13 stocks with deep USDC pools, 33 Aerodrome CL pools, $13.66M of pool liquidity. A $1,000 buy quotes between -0.41% and +0.30% of NAV.

### Repositories

- [shareroute](https://github.com/shareroute/shareroute): contracts, terminal and the `swapUsdcForShares` helper other apps import.

Built by [@kamalbuilds](https://github.com/kamalbuilds) for Base Stocks Maxxing, Programmable Stock Markets track. Available to eligible users outside the United States.
