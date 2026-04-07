# ADR-001: Blockchain Platform Selection

## Status
**Accepted**

## Date
2026-04-07

## Context

Capital.ph requires a blockchain platform to enable:
1. Low-cost, instant cross-border remittance settlement
2. On-chain collateralized microlending
3. Integration with Philippine fiat rails (PHP on/off ramps)
4. Regulatory compliance hooks (KYC/AML)

We evaluated three primary candidates:
- **Stellar** (purpose-built for payments and financial inclusion)
- **Polygon** (EVM-compatible L2 with broad DeFi ecosystem)
- **Solana** (high-throughput L1 with growing DeFi presence)

## Decision

**We will build Capital.ph on the Stellar network.**

## Rationale

### 1. Mission Alignment

Stellar was designed specifically for cross-border payments and financial inclusion — the exact use case Capital.ph addresses. The Stellar Development Foundation's mission statement directly aligns with ours:

> "Create equitable access to the global financial system"

This alignment increases our chances of ecosystem support, grants, and strategic partnership.

### 2. Existing Philippine Infrastructure

**Coins.ph has been a Stellar anchor since 2016.** This provides:
- Established USDC/XLM ↔ PHP conversion rails
- 22,000+ cash-out locations nationwide
- Proven integration patterns we can leverage

No other blockchain has this level of established Philippine fiat infrastructure.

### 3. Protocol-Level Compliance Features

Stellar's SEP (Stellar Ecosystem Proposal) standards provide built-in compliance hooks:

| SEP | Purpose | Capital.ph Usage |
|-----|---------|------------------|
| SEP-10 | Authentication | Wallet/user verification |
| SEP-12 | KYC API | Share KYC across anchors |
| SEP-24 | Deposit/Withdrawal | Fiat on/off ramp flows |
| SEP-31 | Cross-border Payments | OFW remittance routing |

These are protocol-level standards, not afterthoughts — reducing our compliance integration burden.

### 4. Transaction Economics

| Metric | Stellar | Polygon | Solana |
|--------|---------|---------|--------|
| Transaction Cost | ~$0.00001 | ~$0.01-0.05 | ~$0.00025 |
| Finality | 3-5 sec | 2-3 sec | ~400ms |
| Cost for 1M transactions | ~$10 | ~$10,000-50,000 | ~$250 |

For microlending with small loan sizes (₱5,000-50,000), transaction costs as a percentage of principal matter. Stellar's near-zero costs preserve margins.

### 5. Smart Contract Capability (Soroban)

Stellar's Soroban smart contract platform (Rust-based) is now production-ready and supports our lending logic requirements:
- Collateral locking
- Loan issuance with terms
- Automated repayment/liquidation
- On-chain credit history

While Soroban is newer than Solidity, it is sufficient for our relatively simple contract requirements.

## Alternatives Considered

### Polygon
**Pros:**
- Mature Solidity ecosystem
- Large developer pool
- Strong DeFi composability

**Cons:**
- No established PH anchor equivalent to Coins.ph
- Higher transaction costs
- Less mission alignment for grants/investment

**Decision:** Polygon remains a viable fallback if Stellar integration proves problematic, but is not our primary choice.

### Solana
**Pros:**
- Highest throughput
- Growing fintech adoption

**Cons:**
- Historical network stability issues
- Limited Philippine fiat rails
- Steep Rust/Anchor learning curve
- Overkill for our transaction volume

**Decision:** Not suitable for our use case and risk profile.

## Consequences

### Positive
- Direct access to Stellar Enterprise Fund and SCF grants
- Leverage existing Coins.ph anchor infrastructure
- Protocol-level compliance standards reduce integration effort
- Strong narrative fit for "financial inclusion" positioning

### Negative
- Smaller developer ecosystem than EVM chains
- Soroban auditors are less abundant than Solidity auditors
- Less DeFi composability if we want to integrate lending pools later

### Mitigations
- Engage Stellar ecosystem auditors early (OtterSec, Halborn)
- Keep contract logic simple to reduce audit complexity
- Design for potential multi-chain future if needed

## References

- [Stellar Network Overview](https://stellar.org)
- [Soroban Smart Contracts](https://soroban.stellar.org)
- [SEP Standards](https://github.com/stellar/stellar-protocol/tree/master/ecosystem)
- [Coins.ph Stellar Anchor History](https://fintechnews.sg/7381/remittance/philippines-now-connected-stellar/)
