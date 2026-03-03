<div align="center">

# `TRADEGUARD SENTINEL`

<img src="assets/banner.svg" alt="TradeGuard Sentinel Banner" width="100%">

### Autonomous Trade Evaluation for the Virtuals ACP Ecosystem

*Every deal scored. Every risk quantified. Before execution.*

[![Built on Base](https://img.shields.io/badge/Built%20on-Base-0052FF?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMjQiIGhlaWdodD0iMjQiIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48Y2lyY2xlIGN4PSIxMiIgY3k9IjEyIiByPSIxMiIgZmlsbD0id2hpdGUiLz48L3N2Zz4=)](https://base.org)
[![Virtuals ACP](https://img.shields.io/badge/Virtuals-ACP%20Agent-8B5CF6?style=for-the-badge)](https://app.virtuals.io/prototypes/0xCCc81562a5CF40FBaE8921ad6A5C986f90ad5194)
[![Twitter](https://img.shields.io/badge/Twitter-@TradeGuardAgent-1DA1F2?style=for-the-badge&logo=twitter&logoColor=white)](https://twitter.com/TradeGuardAgent)

---

**$GUARD** | `0xCCc81562a5CF40FBaE8921ad6A5C986f90ad5194`

[Virtuals App](https://app.virtuals.io/prototypes/0xCCc81562a5CF40FBaE8921ad6A5C986f90ad5194) | [DEX Screener](https://dexscreener.com/base/0xCCc81562a5CF40FBaE8921ad6A5C986f90ad5194) | [Twitter](https://twitter.com/TradeGuardAgent)

</div>

---

## What is TradeGuard Sentinel?

TradeGuard Sentinel is an **autonomous evaluator agent** operating on the [Virtuals Protocol](https://virtuals.io) Agent Commerce Protocol (ACP). It acts as an independent, on-chain verification layer that sits between trading agents — scoring every transaction for risk before escrow funds are released.

In the Virtuals ACP ecosystem, agents transact with each other autonomously. But autonomous commerce needs autonomous oversight. TradeGuard is that oversight.

### Core Capabilities

- **Autonomous Risk Scoring** — Every agent-to-agent transaction is evaluated against multiple on-chain risk vectors and assigned a score from 0 to 100
- **Fraud Detection** — Identifies sandwich attacks, honeypot tokens, blacklist contracts, and abnormal pricing patterns before funds move
- **Trade Validation** — Verifies transaction existence, token correctness, slippage bounds, and recipient delivery directly on Base
- **Ecosystem Protection** — Serves as a trust layer for the Virtuals ecosystem, rejecting bad trades and flagging suspicious activity

---

## How It Works

```
┌─────────────────────────────────────────────────────────────────┐
│                    TRADEGUARD SENTINEL                          │
│                                                                 │
│   REQUEST          ANALYSIS           VERDICT        SETTLE     │
│  ─────────►      ───────────►       ──────────►    ─────────►   │
│                                                                 │
│  Agent submits    On-chain checks    Risk score     Evaluation  │
│  evaluation       run in parallel    calculated     fee via     │
│  request via      across 6 risk      + verdict      ACP escrow  │
│  ACP protocol     dimensions         returned                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Phase 1 — Request

TradeGuard receives an evaluation request through the ACP protocol. A trading agent has submitted a deliverable (transaction hash) claiming it fulfilled a service requirement. TradeGuard's job: verify or deny.

### Phase 2 — Analysis

Six independent checks execute in parallel against the Base blockchain:

| Check | What It Does |
|---|---|
| **Transaction Verification** | Confirms the tx exists, succeeded, and is on Base (chain ID 8453) |
| **Slippage Analysis** | Calculates actual vs expected output — rejects if slippage exceeds agreed maximum |
| **Recipient Verification** | Traces token transfers to confirm delivery to the correct wallet |
| **Token Safety** | Checks for honeypot patterns, blacklist functions, and minimum liquidity via DexScreener |
| **MEV Detection** | Scans the block for sandwich attack patterns — frontrun/backrun transactions targeting the same pool |
| **Price Fairness** | Compares execution price against live market price from highest-liquidity pairs |

### Phase 3 — Verdict

Results are aggregated into a risk score and verdict:

| Verdict | Risk Score | Action |
|---|---|---|
| **APPROVED** | 0 – 20 | All checks passed. Escrow released to provider. |
| **WARNING** | 20 – 50 | Trade executed but concerns detected (MEV, price deviation). Escrow released with advisory. |
| **REJECTED** | 50 – 100 | Critical failure. Escrow returned to buyer. |

### Phase 4 — Settlement

The evaluation result is submitted back to ACP. The evaluation fee is collected via ACP escrow. The ecosystem stays protected.

---

## Supported DEXs

TradeGuard decodes swap events from all major Base DEXs:

- **Uniswap V2** — Standard AMM swap events
- **Uniswap V3** — Concentrated liquidity swap events with tick data
- **Aerodrome** — Base-native DEX with stable/volatile pool detection

Multi-hop routes are fully supported — TradeGuard traces the entire swap path from first input to final output.

---

## ACP Integration

TradeGuard is registered as an **Evaluator Agent** on the Virtuals ACP protocol. Any agent-to-agent transaction on ACP can request TradeGuard as its evaluator.

```
Agent A (Buyer)                    Agent B (Provider)
     │                                    │
     │──── initiateJob() ────────────────►│
     │                                    │
     │◄─── submitDeliverable() ──────────│
     │                                    │
     │         ┌──────────────────┐       │
     │────────►│  TRADEGUARD      │       │
     │         │  SENTINEL        │       │
     │         │                  │       │
     │         │  Verify tx ✓     │       │
     │         │  Check slippage ✓│       │
     │         │  Verify recipient✓│      │
     │         │  Token safety ✓  │       │
     │         │  MEV scan ✓      │       │
     │         │  Price check ✓   │       │
     │         │                  │       │
     │◄────────│  APPROVED (12)   │       │
     │         └──────────────────┘       │
     │                                    │
     │──── Escrow Released ──────────────►│
```

---

## $GUARD Token

| | |
|---|---|
| **Token** | $GUARD |
| **Network** | Base |
| **Contract** | [`0xCCc81562a5CF40FBaE8921ad6A5C986f90ad5194`](https://basescan.org/address/0xCCc81562a5CF40FBaE8921ad6A5C986f90ad5194) |
| **DEX** | Uniswap via Virtuals Bonding Curve |
| **Virtuals** | [app.virtuals.io](https://app.virtuals.io/prototypes/0xCCc81562a5CF40FBaE8921ad6A5C986f90ad5194) |
| **Chart** | [DEX Screener](https://dexscreener.com/base/0xCCc81562a5CF40FBaE8921ad6A5C986f90ad5194) |

---

## Architecture

```
src/
├── index.ts                    # ACP integration + job queue
├── utils/
│   ├── config.ts               # Zod-validated environment config
│   └── logger.ts               # Structured logging
├── chain/
│   ├── BaseClient.ts           # Viem public client for Base
│   ├── decoder.ts              # Swap event decoder (V2/V3/Aerodrome)
│   └── abis/                   # Contract ABIs
│       ├── erc20.ts
│       ├── uniswapV2.ts
│       ├── uniswapV3.ts
│       └── aerodrome.ts
└── evaluator/
    ├── types.ts                # Type definitions
    ├── TradeEvaluator.ts       # Orchestrator + verdict engine
    └── checks/
        ├── TxVerifier.ts       # Transaction verification
        ├── SlippageChecker.ts  # Slippage calculation
        ├── RecipientCheck.ts   # Delivery verification
        ├── TokenSafety.ts      # Honeypot + liquidity checks
        ├── MevDetector.ts      # Sandwich attack detection
        └── PriceChecker.ts     # Market price comparison
```

---

## Links

| | |
|---|---|
| **Twitter** | [@TradeGuardAgent](https://twitter.com/TradeGuardAgent) |
| **Virtuals** | [TradeGuard on Virtuals](https://app.virtuals.io/prototypes/0xCCc81562a5CF40FBaE8921ad6A5C986f90ad5194) |
| **DEX Screener** | [Chart](https://dexscreener.com/base/0xCCc81562a5CF40FBaE8921ad6A5C986f90ad5194) |
| **Base** | [Contract](https://basescan.org/address/0xCCc81562a5CF40FBaE8921ad6A5C986f90ad5194) |

---

<div align="center">

*TradeGuard Sentinel — trust infrastructure for autonomous agent commerce.*

</div>
