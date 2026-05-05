<div align="center">
  <a href="https://slipless.xyz">
    <img src=".github/hero.png" alt="Slipless — Trade at the price you actually saw" width="100%" />
  </a>
</div>

<br />

<div align="center">
  <a href="https://slipless.xyz">slipless.xyz</a>
  &nbsp;·&nbsp;
  <a href="https://app.slipless.xyz">app</a>
  &nbsp;·&nbsp;
  <a href="https://docs.slipless.xyz">docs</a>
  &nbsp;·&nbsp;
  <a href="https://twitter.com/slipless">twitter</a>
</div>

<p align="center">
  <img alt="status" src="https://img.shields.io/badge/status-v0.3%20testnet-5cd8ff?style=flat-square" />
  <img alt="license" src="https://img.shields.io/badge/license-MIT-ff6bdb?style=flat-square" />
  <img alt="repos" src="https://img.shields.io/badge/repos-20-b965ff?style=flat-square" />
</p>

---

> ### Trade at the price you actually saw.

Slipless is a **perpetuals exchange that rebates the difference when execution is worse than the price you saw.**
Off-chain matching, on-chain settlement, no MEV tax. The protocol pays — not the trader.

This account holds the open-source stack that makes that possible.

<br />

## ◇ Solidity

The on-chain trust anchors. Audited contracts that own the protocol's state.

<table width="100%">
<tr>
<td width="33%" valign="top">

🔐 [`limit-order-protocol`](https://github.com/slipless-dex/limit-order-protocol)
*Off-chain signed orders, on-chain settlement.*

</td>
<td width="33%" valign="top">

📈 [`perpetuals`](https://github.com/slipless-dex/perpetuals)
*Position bookkeeping, lazy funding, liquidations.*

</td>
<td width="33%" valign="top">

🛣️ [`universal-router`](https://github.com/slipless-dex/universal-router)
*V2 + V3 + perps in one transaction.*

</td>
</tr>
<tr>
<td valign="top">

🪪 [`permit2`](https://github.com/slipless-dex/permit2)
*EIP-712 signed token allowances.*

</td>
<td valign="top">

🔭 [`oracle`](https://github.com/slipless-dex/oracle)
*TWAP + EMA + Chainlink-adapter feeds.*

</td>
<td valign="top">

🏛️ [`governance`](https://github.com/slipless-dex/governance)
*SLIP token, OZ Governor, Timelock.*

</td>
</tr>
</table>

<br />

## ◇ TypeScript SDKs

Every primitive a builder needs to integrate Slipless. Bigint-rational math, zero floats anywhere money is involved.

<table width="100%">
<tr>
<td width="33%" valign="top">

🧮 [`sdk-core`](https://github.com/slipless-dex/sdk-core)
*Currency, Token, Price, Fraction. Zero deps.*

</td>
<td width="33%" valign="top">

🌊 [`v2-sdk`](https://github.com/slipless-dex/v2-sdk)
*Constant-product (xy = k) AMM SDK.*

</td>
<td width="33%" valign="top">

🪡 [`v3-sdk`](https://github.com/slipless-dex/v3-sdk)
*Concentrated liquidity. Tick math.*

</td>
</tr>
<tr>
<td valign="top">

🔀 [`router-sdk`](https://github.com/slipless-dex/router-sdk)
*Mixed routes across V2 / V3 / perps.*

</td>
<td valign="top">

🧠 [`smart-order-router`](https://github.com/slipless-dex/smart-order-router)
*Pathfinder + multi-route splitter.*

</td>
<td valign="top">

🛰️ [`sdk`](https://github.com/slipless-dex/sdk)
*REST + WebSocket + EIP-712 signing.*

</td>
</tr>
<tr>
<td valign="top">

🧩 [`widgets`](https://github.com/slipless-dex/widgets)
*Embeddable React `<SwapWidget />`.*

</td>
<td valign="top">

📜 [`token-lists`](https://github.com/slipless-dex/token-lists)
*Tokenlist schema, fetch, diff.*

</td>
<td valign="top">

📊 [`analytics-events`](https://github.com/slipless-dex/analytics-events)
*Type-safe event taxonomy.*

</td>
</tr>
<tr>
<td valign="top">

📞 [`redux-multicall`](https://github.com/slipless-dex/redux-multicall)
*Microtask-batched Multicall3 reads.*

</td>
<td valign="top"></td>
<td valign="top"></td>
</tr>
</table>

<br />

## ◇ Infrastructure

The shared truth — addresses, ABIs, devops. Single-source so the rest of the stack never drifts.

<table width="100%">
<tr>
<td width="33%" valign="top">

🔣 [`abi`](https://github.com/slipless-dex/abi)
*viem-typed ABIs for every contract.*

</td>
<td width="33%" valign="top">

📍 [`deployments`](https://github.com/slipless-dex/deployments)
*Canonical addresses per chain.*

</td>
<td width="33%" valign="top">

🛠️ [`cli`](https://github.com/slipless-dex/cli)
*Devops CLI.*

</td>
</tr>
</table>

<br />

## ◇ Frontend

✨ [`interface`](https://github.com/slipless-dex/interface) — Next.js 15 trading UI. Same prismatic palette as slipless.xyz, App Router server components, viem + wagmi v2, lightweight-charts.

<br />

---

## Why Slipless

| | |
| ---: | --- |
| **0 bps** | effective slippage — protocol rebates execution-vs-quote difference |
| **20 ms** | P95 match latency at the matcher boundary |
| **50×** | max leverage on majors |
| **MIT** | every package, top to bottom |

<br />

<div align="center">

**The bug is the spread. We pay it.**

<sub>© 2026 Slipless Labs · Built with viem, wagmi, foundry, and a lot of bigint math.</sub>

</div>
