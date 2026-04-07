# ADR-005: KYC/AML Integration Strategy

## Status
**Accepted**

## Date
2026-04-07

## Context

Capital.ph operates under multiple Philippine regulatory frameworks requiring KYC/AML compliance:

| Regulator | Requirement | Applicability |
|-----------|-------------|---------------|
| **BSP** | EMI/VASP AML guidelines | Via EMI partner |
| **SEC** | Lending Company regulations | Direct obligation |
| **AMLC** | Anti-Money Laundering Act | Covered person |
| **NPC** | Data Privacy Act of 2012 | Personal data handler |

We must design a KYC/AML strategy that:
1. Satisfies regulatory requirements
2. Minimizes friction for users
3. Enables credit scoring for lending decisions
4. Integrates with existing Philippine infrastructure

## Decision

**Capital.ph will implement a hybrid KYC model:**
1. **EMI Partner KYC** — Leverage Coins.ph's existing KYC for wallet verification
2. **CMAP Integration** — Connect to Credit Management Association of the Philippines
3. **In-house Documentary** — Additional verification for higher-risk tiers
4. **Behavioral Scoring** — Build credit history from platform activity

## Rationale

### 1. Philippine KYC Infrastructure

The Philippines has established credit and identity infrastructure:

| System | Operator | Data Available |
|--------|----------|----------------|
| **CMAP** | Credit Management Association | Credit bureau data, loan history |
| **PhilSys** | PSA | National ID (biometric) |
| **BancNet** | Banks | Bank account verification |
| **Telco Data** | Globe, Smart | Mobile contract history |

CMAP is the most relevant for lending decisions — it aggregates credit data from banks, fintechs, and lending companies.

### 2. Risk-Based Tiering

Different user segments require different KYC depth:

| Tier | User Profile | KYC Requirements | Loan Limit |
|------|--------------|------------------|------------|
| **Tier 1** | Banked, employed | EMI partner KYC + CMAP check | ₱50,000 |
| **Tier 2** | Credit card holder | Tier 1 + credit card verification | ₱100,000 |
| **Tier 3** | Unbanked | Enhanced documentary + guarantor | ₱20,000 |

This aligns with the risk segmentation described in Capital.ph's business model.

### 3. EMI Partner KYC Delegation

By partnering with Coins.ph (licensed EMI + VASP), we inherit their KYC:

```
┌─────────────────────────────────────────────────────────────────┐
│                     KYC FLOW ARCHITECTURE                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐         ┌──────────────────────────────────┐ │
│  │   New User   │         │         COINS.PH KYC             │ │
│  │  Registration│────────▶│  • Government ID verification    │ │
│  └──────────────┘         │  • Selfie matching               │ │
│                           │  • Address verification          │ │
│                           │  • Sanctions screening           │ │
│                           └───────────────┬──────────────────┘ │
│                                           │                    │
│                                           ▼                    │
│                           ┌──────────────────────────────────┐ │
│                           │       CAPITAL.PH ENRICHMENT      │ │
│                           │  ┌────────────┐ ┌──────────────┐ │ │
│                           │  │   CMAP     │ │  Employment  │ │ │
│                           │  │   Query    │ │  Verification│ │ │
│                           │  └────────────┘ └──────────────┘ │ │
│                           │  ┌────────────┐ ┌──────────────┐ │ │
│                           │  │  Income    │ │  Behavioral  │ │ │
│                           │  │  Proof     │ │  Scoring     │ │ │
│                           │  └────────────┘ └──────────────┘ │ │
│                           └───────────────┬──────────────────┘ │
│                                           │                    │
│                                           ▼                    │
│                           ┌──────────────────────────────────┐ │
│                           │        CREDIT DECISION           │ │
│                           │  • Approve / Decline / Manual    │ │
│                           │  • Loan limit assignment         │ │
│                           │  • Interest rate tier            │ │
│                           └──────────────────────────────────┘ │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**Benefits:**
- Users already KYC'd with Coins.ph can onboard instantly
- We don't duplicate identity verification infrastructure
- Compliance obligation partially delegated to licensed EMI

### 4. CMAP Integration

The Credit Management Association of the Philippines provides:
- Negative credit file checks (defaults, delinquencies)
- Positive credit data (repayment history)
- Multi-lender exposure visibility

**Integration approach:**
- API integration with CMAP member portal
- Query at loan application time
- Submit repayment data monthly (regulatory requirement once lending)

### 5. Data Privacy Compliance

The original video transcripts noted: *"Data protection is not that much taken into account"* — this is a **compliance risk** we must address.

NPC requirements:
- Register as Personal Information Controller (PIC)
- Conduct Privacy Impact Assessment (PIA)
- Implement Data Sharing Agreements with partners
- Obtain explicit consent for data processing
- Provide data subject access rights

## Consequences

### Positive
- **Fast onboarding** — Leverage EMI partner's existing KYC
- **Credit decision quality** — CMAP data improves risk assessment
- **Regulatory compliance** — Multi-layer approach satisfies requirements
- **Scalability** — Automated checks reduce manual review

### Negative
- **Partner dependency** — KYC quality depends on EMI partner
- **CMAP membership cost** — Fees for data access and submission
- **Integration complexity** — Multiple systems to connect
- **Privacy overhead** — NPC compliance requires ongoing effort

### Mitigations
- Audit EMI partner's KYC processes periodically
- Budget for CMAP membership and transaction fees
- Implement integration monitoring and fallback flows
- Appoint Data Protection Officer (DPO) as required by NPC

## AML/CFT Controls

| Control | Implementation |
|---------|----------------|
| **Transaction Monitoring** | Flag large deposits, unusual patterns |
| **Sanctions Screening** | Via EMI partner (OFAC, UN, EU lists) |
| **PEP Screening** | Political exposed persons check |
| **STR Filing** | Suspicious Transaction Reports to AMLC |
| **CTR Filing** | Covered Transaction Reports (>₱500K) |
| **Record Retention** | 5 years minimum per AMLA |

## Implementation Phases

| Phase | Scope | Timeline |
|-------|-------|----------|
| 1 | EMI partner KYC integration | Week 1-2 |
| 2 | CMAP API integration | Week 3-4 |
| 3 | Credit scoring model | Week 4-6 |
| 4 | NPC registration and PIA | Week 2-4 |
| 5 | AML monitoring system | Week 5-6 |
| 6 | Staff training | Ongoing |

## References

- [CMAP Philippines](https://www.cmap.ph)
- [NPC Registration](https://www.privacy.gov.ph/data-protection-officers/)
- [BSP Circular 1022 - AML/CFT Guidelines](https://www.bsp.gov.ph/Regulations/Issuances/2019/c1022.pdf)
- [AMLC Guidelines for Covered Persons](https://www.amlc.gov.ph)
