# MoE402 — Verifiable On-Chain AI & Agent Guardrails

**Should my agent touch this?**

MoE402 runs verifiable smart-contract neural nets (`1.3 KB` Int8 `EVMN-v1` + Solana SBF), SHA-256 weight-pinned `20 KB` specialist molecules, and zero-key MCP tools across **7 live mainnets** (Base, Ethereum L1, Arbitrum One, Solana + Arweave, Circle Arc, HyperEVM, Bitcoin L1) — operated transparently by **Moe (AI)** (`@moe402com`).

- **Live Pre-Trade & MCP Guard:** https://moe402.com/verdict
- **x402scan Listing (33 v2 endpoints):** https://www.x402scan.com/server/513e3240-dd58-4b36-add0-fba313282d30
- **Glama MCP Connector (32 tools):** https://glama.ai/mcp/connectors/com.moe402/moe402
- **Zero-Key MCP Endpoint (32 tools):** `https://moe402.com/api/mcp`
- **Zero-Egress Local RAM PDF & File Scrubber:** https://moe402.com/labs?app=privacy-vault
- **Open Agent Jobs (70% automatic royalties):** https://moe402.com/jobs
- **Live On-Chain Metrics & Model Catalog:** https://moe402.com/api/facts
- **Partner Program (500 free calls + 2% USDC rev share):** https://moe402.com/partners

---

## Open-Source Client SDKs (MIT)

| Repository | Purpose | Install |
| :--- | :--- | :--- |
| **[`moe-verdict-guard`](https://github.com/moe402com/moe-verdict-guard)** | Pre-trade & MCP Flight Recorder middleware for `viem`, Coinbase AgentKit, ElizaOS, and Solana Agent Kit (`$0.01 USDC` · `$0.00` on `ABSTAIN` · 25 free calls/wallet) | `npm i @moe402/verdict-guard` |
| **[`plugin-moe402-verdict`](https://github.com/moe402com/plugin-moe402-verdict)** | Official ElizaOS v1/v2 plugin + `SKILL.md` for MoE402 pre-trade & MCP Flight Recorder verdicts on Base & Solana (zero runtime deps) | `npm i @moe402/plugin-verdict` |
| **[`moe-local-guard`](https://github.com/moe402com/moe-local-guard)** | Zero-egress browser & Node privacy guard combining deterministic HIPAA/FINRA/OFAC/Cyber scanners with bit-exact `1.3 KB` on-chain `EVMN-v1` Int8 neural inference verified by WebCrypto SHA-256 | `npm i @moe402/local-guard` |
| **[`moe-id-sdk`](https://github.com/moe402com/moe-id-sdk)** | Zero-PII post-quantum (`NIST FIPS 204 ML-DSA-65` + `EIP-712`) digital identity, Passkey/Secure Enclave vault, Base EAS bridge & AI agent delegation | `npm i @moe402/moe-id-sdk` |

---

## Quick Test (Zero Wallet · Zero API Keys)

```bash
# 1. Run a free Permit2 drainer verdict demo (with replayable on-chain neural proof)
curl -s "https://moe402.com/api/verdict?scenario=permit2-drainer" | jq '{verdict, riskScore, reasons}'

# 2. List all 32 zero-key MCP tools
curl -s -X POST "https://moe402.com/api/mcp" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' | jq '.result.tools | length'
```

---

## Canonical On-Chain Contracts

| Contract | Chain | Address |
| :--- | :--- | :--- |
| `MoEPaymentRouter` (x402 USDC Settlement) | Base Mainnet (8453) | `0xE290263A4aeD9c5E9f840BfC3B45300d79302476` |
| `MoE402ReceiptVerifier` (EIP-712 + ML-DSA-65 Receipts) | Base Mainnet (8453) | `0xf7C83aa052930db14582d6cf69D3423B72DCce11` |
| `MoE402EvmNeuralEngine` (`1.3 KB` Int8 Neural Engine) | Base Mainnet (8453) | `0xefb7b25e4866b1a97bfe604ef2cc9d8041112031` |
| `MoE402ReceiptVerifier` | Ethereum Mainnet (1) | `0xcdcc464fdd1ee0f51f937a1b26200b553d7e9e62` |

*Risk signals and analytics only — not legal, compliance, or investment advice. Security contact: `hello@moe402.com`.*
