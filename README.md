<div align="center">
  <br />
  <a href="https://slipless.xyz">
    <img src=".github/logo.png" width="160" alt="Slipless" />
  </a>
  <br /><br />

  ### hi, i'm slipless 👋

  building a perpetuals exchange that **rebates the difference** when execution is worse than the price you saw.

  off-chain matching · on-chain settlement · no MEV tax

  <br />

  <a href="https://slipless.xyz">website</a> &nbsp;·&nbsp;
  <a href="https://app.slipless.xyz">app</a> &nbsp;·&nbsp;
  <a href="https://slipless-dex.github.io/docs/">docs</a> &nbsp;·&nbsp;
  <a href="https://twitter.com/slipless">twitter</a>

  <br /><br />

  <img alt="status"  src="https://img.shields.io/badge/status-v0.3%20testnet-5cd8ff?style=for-the-badge&labelColor=06080d" />&nbsp;
  <img alt="license" src="https://img.shields.io/badge/license-MIT-ff6bdb?style=for-the-badge&labelColor=06080d" />&nbsp;
  <img alt="repos"   src="https://img.shields.io/badge/repos-20-b965ff?style=for-the-badge&labelColor=06080d" />
</div>

<br />

## 🛠️ what i'm working on

> the open-source stack for **slipless** — every package free and MIT-licensed.

<details open>
<summary><b>◇ on-chain</b> &nbsp;·&nbsp; six solidity repos</summary>

<br />

| | |
| :-- | :-- |
| 🔐 [`limit-order-protocol`](https://github.com/slipless-dex/limit-order-protocol) | off-chain signed orders, on-chain settlement |
| 📈 [`perpetuals`](https://github.com/slipless-dex/perpetuals) | positions, lazy funding, liquidations |
| 🛣️ [`universal-router`](https://github.com/slipless-dex/universal-router) | V2 + V3 + perps in one transaction |
| 🪪 [`permit2`](https://github.com/slipless-dex/permit2) | EIP-712 signed token allowances |
| 🔭 [`oracle`](https://github.com/slipless-dex/oracle) | TWAP + EMA + Chainlink-adapter feeds |
| 🏛️ [`governance`](https://github.com/slipless-dex/governance) | SLIP token, OZ Governor, Timelock |

</details>

<details open>
<summary><b>◇ typescript sdks</b> &nbsp;·&nbsp; ten npm packages</summary>

<br />

| | |
| :-- | :-- |
| 🧮 [`sdk-core`](https://github.com/slipless-dex/sdk-core) | currency, token, price, fraction primitives |
| 🌊 [`v2-sdk`](https://github.com/slipless-dex/v2-sdk) | constant-product (xy = k) AMM SDK |
| 🪡 [`v3-sdk`](https://github.com/slipless-dex/v3-sdk) | concentrated liquidity + tick math |
| 🔀 [`router-sdk`](https://github.com/slipless-dex/router-sdk) | mixed routes across V2 / V3 / perps |
| 🧠 [`smart-order-router`](https://github.com/slipless-dex/smart-order-router) | pathfinder + multi-route splitter |
| 🛰️ [`sdk`](https://github.com/slipless-dex/sdk) | REST + WebSocket + EIP-712 signing |
| 🧩 [`widgets`](https://github.com/slipless-dex/widgets) | embeddable react `<SwapWidget />` |
| 📜 [`token-lists`](https://github.com/slipless-dex/token-lists) | tokenlist schema, fetch, diff |
| 📊 [`analytics-events`](https://github.com/slipless-dex/analytics-events) | type-safe event taxonomy |
| 📞 [`redux-multicall`](https://github.com/slipless-dex/redux-multicall) | microtask-batched multicall3 reads |

</details>

<details open>
<summary><b>◇ infrastructure</b> &nbsp;·&nbsp; the shared truth</summary>

<br />

| | |
| :-- | :-- |
| 🔣 [`abi`](https://github.com/slipless-dex/abi) | viem-typed ABIs for every contract |
| 📍 [`deployments`](https://github.com/slipless-dex/deployments) | canonical addresses per chain |
| 🛠️ [`cli`](https://github.com/slipless-dex/cli) | devops CLI |

</details>

<details open>
<summary><b>◇ frontend</b></summary>

<br />

| | |
| :-- | :-- |
| ✨ [`interface`](https://github.com/slipless-dex/interface) | next.js 15 trading UI · server components · viem + wagmi v2 |

</details>

<br />

## 📐 stack

<p>
  <img alt="solidity"   src="https://img.shields.io/badge/solidity-0.8.26-b965ff?style=flat-square&labelColor=06080d" />
  <img alt="typescript" src="https://img.shields.io/badge/typescript-5.6-5cd8ff?style=flat-square&labelColor=06080d" />
  <img alt="viem"       src="https://img.shields.io/badge/viem-2.21-ff6bdb?style=flat-square&labelColor=06080d" />
  <img alt="next"       src="https://img.shields.io/badge/next.js-15-ffe7d6?style=flat-square&labelColor=06080d" />
  <img alt="foundry"    src="https://img.shields.io/badge/foundry-nightly-c5d4ff?style=flat-square&labelColor=06080d" />
  <img alt="vitest"     src="https://img.shields.io/badge/vitest-2.1-d6ffea?style=flat-square&labelColor=06080d" />
</p>

<br />

## 📊 by the numbers

| | |
| ---: | :--- |
| **0 bps** | effective slippage — we rebate the execution-vs-quote gap |
| **20 ms** | p95 match latency at the matcher boundary |
| **50×** | max leverage on majors |
| **20** | open-source repos in the stack |
| **MIT** | every package, top to bottom |

<br />

---

<div align="center">
  <sub>© 2026 slipless labs · the bug is the spread, we pay it</sub>
</div>
