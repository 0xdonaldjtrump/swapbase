# SwapBase

Swap **ETH ⇄ USDC on Base** and choose the provider yourself:

- Uniswap v3 (SwapRouter02) – direct on-chain
- PancakeSwap v3 – direct on-chain
- Aerodrome (Slipstream) – direct on-chain
- Jumper (LI.FI API) – aggregator
- Velora / ParaSwap (Market API) – aggregator

The page compares all providers, marks the best quote and lets you pick any of them.
No fee is charged by SwapBase. Every swap carries Base Builder Code `bc_vn7p3dgi` (ERC-8021).

Single static page (`index.html` + local `ethers.umd.min.js`), works on GitHub Pages.
