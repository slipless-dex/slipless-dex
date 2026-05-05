<div align="center">
  <a href="https://slipless.xyz">
    <img src=".github/logo.svg" width="180" alt="Slipless" />
  </a>
</div>

<h1 align="center">Slipless</h1>

<p align="center">
  <strong>Trade at the price you actually saw.</strong>
</p>

<p align="center">
  <a href="https://slipless.xyz">slipless.xyz</a> &middot;
  <a href="https://app.slipless.xyz">app</a> &middot;
  <a href="https://docs.slipless.xyz">docs</a> &middot;
  <a href="https://twitter.com/slipless">twitter</a>
</p>

---

Slipless is a perpetuals exchange that **rebates the difference when execution is worse than the price you saw**. Off-chain matching, on-chain settlement, no MEV tax. The protocol pays — not the trader.

This account holds the open-source stack that powers it.

## Solidity

| | |
| --- | --- |
| 🔐 [`limit-order-protocol`](https://github.com/slipless-dex/limit-order-protocol) | Off-chain signed orders, on-chain settlement. Trust anchor. |
| 📈 [`perpetuals`](https://github.com/slipless-dex/perpetuals) | Position bookkeeping, lazy funding, permissionless liquidations. |
| 🛣️ [`universal-router`](https://github.com/slipless-dex/universal-router) | Multi-step swap router (V2 + V3 + perps in one tx). |
| 🪪 [`permit2`](https://github.com/slipless-dex/permit2) | EIP-712 signed token allowances. |
| 🔭 [`oracle`](https://github.com/slipless-dex/oracle) | TWAP, EMA, and Chainlink-adapter price feeds. |
| 🏛️ [`governance`](https://github.com/slipless-dex/governance) | SLIP token + OZ Governor + Timelock. |

## TypeScript SDKs

| | |
| --- | --- |
| 🧮 [`sdk-core`](https://github.com/slipless-dex/sdk-core) | Currency, Token, Price, Fraction. Zero deps. |
| 🌊 [`v2-sdk`](https://github.com/slipless-dex/v2-sdk) | Constant-product (xy = k) AMM SDK. |
| 🪡 [`v3-sdk`](https://github.com/slipless-dex/v3-sdk) | Concentrated-liquidity SDK. Tick math + sqrtPriceX96. |
| 🔀 [`router-sdk`](https://github.com/slipless-dex/router-sdk) | Mixed routes across V2 / V3 / perps. |
| 🧠 [`smart-order-router`](https://github.com/slipless-dex/smart-order-router) | Pathfinder + multi-route splitter, gas-adjusted. |
| 🛰️ [`sdk`](https://github.com/slipless-dex/sdk) | REST + WebSocket client, EIP-712 signing, position math. |
| 🧩 [`widgets`](https://github.com/slipless-dex/widgets) | Embeddable React `<SwapWidget />` for any dApp. |
| 📜 [`token-lists`](https://github.com/slipless-dex/token-lists) | Tokenlist schema + fetch + diff. |
| 📊 [`analytics-events`](https://github.com/slipless-dex/analytics-events) | Type-safe event taxonomy + sinks. |
| 📞 [`redux-multicall`](https://github.com/slipless-dex/redux-multicall) | Microtask-batched Multicall3 reads. |

## Infrastructure

| | |
| --- | --- |
| 🔣 [`abi`](https://github.com/slipless-dex/abi) | Hand-written, viem-typed ABIs for every contract. |
| 📍 [`deployments`](https://github.com/slipless-dex/deployments) | Canonical contract addresses per chain. |
| 🛠️ [`cli`](https://github.com/slipless-dex/cli) | Devops CLI. |

## Frontend

| | |
| --- | --- |
| ✨ [`interface`](https://github.com/slipless-dex/interface) | Next.js 15 trading UI. Same palette as slipless.xyz. |

---

<p align="center">
  <sub>© 2026 Slipless Labs · MIT licensed across the stack</sub>
</p>
