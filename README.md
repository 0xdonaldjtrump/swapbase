# SwapBase

Multi-DEX token swap on **Base** — pick the provider yourself.

- **Providers:** Aerodrome (Slipstream), Uniswap v3, PancakeSwap v3 (direct on-chain), Jumper (LI.FI) and Velora (aggregators)
- **Tokens:** ETH, USDC, USDT, DAI, cbETH, AERO, VIRTUAL, MORPHO, CAKE, WELL, CLANKER and 12 memecoins (BRETT, DEGEN, TOSHI, MFER, KEYCAT, HIGHER, MOG, SPX6900, PEPE, DOGINME, MIGGLES, BENJI). Contracts are hard-coded and checked on-chain (decimals) before use.
- **Bridge:** ETH and USDC between 50+ EVM networks via LI.FI (quotes are validated against LI.FI's official contract per network before use)
- **Limit orders:** set the minimum you want to receive; the page checks every 30 s while open, alerts you when the price is reached and you confirm in your wallet
- **Wallets:** picker for all detected wallets (EIP-6963), switch account / switch wallet / disconnect while in use
- **Languages:** English / Polski (switch in the header)
- **Fee:** 0.1% of the amount received, shown before you confirm. Uniswap/PancakeSwap/Aerodrome routers pay it to the SwapBase wallet; Velora as partner fee; Jumper as integrator fee.
- Every swap carries Base Builder Code `bc_vn7p3dgi` (ERC-8021).

Static site (`index.html`, `ethers.umd.min.js`, `icons/`, `fonts/`), works on GitHub Pages.
Fonts: Sora and Inter (SIL Open Font License, see `fonts/`). Token logos: Trust Wallet assets repository.
