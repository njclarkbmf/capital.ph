# ADR-002: EMI Partnership Strategy

## Status
**Accepted**

## Date
2026-04-07

## Context

Capital.ph's original business model assumed direct ownership of an Electronic Money Issuer (EMI) license from the Bangko Sentral ng Pilipinas (BSP). This would enable:
- Direct issuance of prepaid cards (NationLink)
- E-wallet operations
- Direct deposit acceptance
- Full control of the remittance-to-lending flow

**Critical Finding:** After regulatory review, we determined that Capital.ph does **not** hold a valid EMI license. This creates a fundamental compliance gap — without EMI status, we cannot legally:
- Issue prepaid cards
- Hold customer e-money balances
- Process the remittance → card loading flow as originally designed

We must determine an alternative strategy to operate within Philippine regulatory frameworks.

## Decision

**Capital.ph will partner with an existing BSP-licensed EMI rather than seek its own license.**

Our primary EMI partner target is **DCPAY Philippines, Inc. (Coins.ph)**, with **PDAX** as a secondary option.

## Rationale

### 1. Speed to Market

| Path | Timeline | Capital Requirement |
|------|----------|---------------------|
| Apply for new EMI license | 12-18 months | ₱100M+ |
| Acquire dormant EMI | 6-12 months | ₱50-150M |
| Partner with existing EMI | 2-4 months | Partnership terms |

Given our funding constraints and market timing, the partnership model is the only viable path.

### 2. Coins.ph (DCPAY) as Primary Partner

Coins.ph is uniquely positioned:

| Capability | Status |
|------------|--------|
| EMI License | ✓ BSP-licensed (DCPAY Philippines, Inc.) |
| VASP License | ✓ BSP-registered Virtual Asset Service Provider |
| Stellar Anchor | ✓ Active since 2016 |
| API Infrastructure | ✓ Developer-friendly APIs |
| Cash-out Network | ✓ 22,000+ locations nationwide |
| OFW Presence | ✓ Established remittance corridors |

This eliminates two major compliance gaps (EMI + VASP) with a single partnership.

### 3. Regulatory Clarity

By partnering rather than licensing:
- Capital.ph operates as a **technology/lending provider**, not a money services business
- EMI compliance obligations remain with the licensed partner
- We focus on SEC Lending Company registration (simpler requirement)
- Clearer liability boundaries

### 4. PDAX as Secondary Option

PDAX (Philippine Digital Asset Exchange) holds both EMI and VASP licenses and supports EVM-compatible chains. If Stellar integration proves challenging or if we want multi-chain optionality, PDAX provides a backup path.

## Partnership Model Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                   PARTNERSHIP ARCHITECTURE                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                    COINS.PH (EMI + VASP)                 │  │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────────────┐ │  │
│  │  │  E-Wallet  │  │   USDC/    │  │  Stellar Anchor    │ │  │
│  │  │  Services  │  │   XLM      │  │  (PHP ↔ Crypto)    │ │  │
│  │  └─────┬──────┘  └─────┬──────┘  └─────────┬──────────┘ │  │
│  │        │               │                   │            │  │
│  │        └───────────────┴───────────────────┘            │  │
│  │                        │                                │  │
│  │                        ▼ API                            │  │
│  └────────────────────────┼─────────────────────────────────┘  │
│                           │                                    │
│  ┌────────────────────────┼─────────────────────────────────┐  │
│  │               CAPITAL.PH (Lending Company)               │  │
│  │                        │                                 │  │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────────────┐ │  │
│  │  │   Lending  │  │    KYC/    │  │  Soroban Contract  │ │  │
│  │  │   Engine   │  │   Credit   │  │  (Collateral Mgmt) │ │  │
│  │  └────────────┘  └────────────┘  └────────────────────┘ │  │
│  │                                                          │  │
│  │  ┌────────────┐  ┌────────────┐                         │  │
│  │  │  Customer  │  │ Collection │                         │  │
│  │  │   Portal   │  │   System   │                         │  │
│  │  └────────────┘  └────────────┘                         │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Integration Points

| Function | Owner | Integration |
|----------|-------|-------------|
| Remittance receipt | Coins.ph | Stellar anchor protocol |
| Fiat conversion (USDC → PHP) | Coins.ph | Anchor off-ramp |
| E-wallet balance | Coins.ph | API read access |
| Collateral locking | Capital.ph | Soroban contract |
| Loan disbursement | Coins.ph | API payout |
| Loan collection | Coins.ph | QR/direct debit |
| KYC verification | Shared | Coins.ph KYC + CMAP |

## Consequences

### Positive
- **Fast market entry** — 2-4 months vs 12-18 months
- **Reduced capital requirement** — No ₱100M+ EMI capitalization
- **Compliance clarity** — EMI obligations stay with licensed partner
- **Stellar integration included** — Coins.ph is already an anchor

### Negative
- **Revenue sharing** — Must share transaction fees with EMI partner
- **Dependency risk** — Business continuity tied to partner relationship
- **Limited control** — Cannot customize e-wallet UX directly
- **API constraints** — Bounded by partner's API capabilities

### Mitigations
- Negotiate long-term partnership with exit provisions
- Design architecture for potential partner substitution (PDAX backup)
- Build our own EMI license application as a 2-year horizon goal

## Alternatives Considered

### Apply for Own EMI License
- **Rejected** due to 12-18 month timeline and ₱100M+ capital requirement
- May pursue as a long-term strategic goal (2-3 year horizon)

### Acquire Dormant EMI Entity
- **Deferred** — Requires ₱50-150M acquisition capital
- Due diligence complexity and regulatory approval uncertainty
- Could reconsider post-initial funding round

### White-Label Infoserve/NationLink
- The original transcript referenced NationLink prepaid cards
- Infoserve (NationLink operator) is a licensed EMI
- **Finding:** No evidence of formal partnership agreement exists
- Coins.ph provides more comprehensive services (EMI + VASP + Stellar)

## References

- [BSP List of Licensed EMIs](https://www.bsp.gov.ph/Lists/Directories/Attachments/7/emi.pdf)
- [Coins.ph Developer Documentation](https://coins.ph/developers)
- [BSP Circular 1108 - VASP Framework](https://www.bsp.gov.ph/Regulations/Issuances/2022/1108.pdf)
