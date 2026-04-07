# Capital.ph Architecture Patterns

## Overview

This document describes the recurring architectural patterns used in the Capital.ph platform. Each pattern addresses a specific challenge in building blockchain-enabled financial services for the Philippine market.

---

## Pattern 1: Stellar Anchor Integration

### Context
Capital.ph needs to convert between blockchain assets (USDC) and Philippine fiat currency (PHP). Direct fiat handling requires EMI licensing, which we do not hold.

### Problem
How do we enable fiat on/off ramps without holding an EMI license?

### Solution
Integrate with a licensed **Stellar Anchor** (Coins.ph) that bridges the gap between blockchain and fiat.

### Structure

```
┌─────────────────────────────────────────────────────────────────┐
│                   ANCHOR INTEGRATION PATTERN                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐                      ┌──────────────────────┐│
│  │    USER      │                      │    STELLAR ANCHOR    ││
│  │              │                      │     (Coins.ph)       ││
│  │  ┌────────┐  │                      │  ┌────────────────┐  ││
│  │  │ Stellar │  │◀────── SEP-24 ──────│  │  Deposit/      │  ││
│  │  │ Wallet  │  │   Interactive Flow   │  │  Withdrawal    │  ││
│  │  └────────┘  │                      │  │  Service       │  ││
│  │              │                      │  └────────────────┘  ││
│  │  ┌────────┐  │                      │  ┌────────────────┐  ││
│  │  │  PHP   │  │◀────── Fiat Rail ────│  │  Bank/E-Wallet │  ││
│  │  │ Account│  │                      │  │  Integration   │  ││
│  │  └────────┘  │                      │  └────────────────┘  ││
│  └──────────────┘                      └──────────────────────┘│
│                                                                 │
│  SEP-10: Authentication (Stellar account proves ownership)      │
│  SEP-12: KYC (Share verification status between services)      │
│  SEP-24: Interactive deposit/withdrawal (Web flow for fiat)    │
│  SEP-31: Cross-border payments (Direct send to destination)    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Implementation Notes
- Use SEP-10 for authentication before any anchor interaction
- Implement SEP-24 web flow for interactive deposit/withdrawal
- Cache KYC status via SEP-12 to avoid re-verification
- Monitor anchor availability; queue transactions during outages

### Trade-offs
| Benefit | Cost |
|---------|------|
| No EMI license needed | Revenue sharing with anchor |
| Proven integration patterns | Dependency on anchor uptime |
| Regulatory compliance inherited | Limited control over UX |

---

## Pattern 2: Collateralized Lending Contract

### Context
Users want to borrow against deposited collateral. The lending process must be trustless (users shouldn't have to trust Capital.ph with their funds).

### Problem
How do we provide transparent, trustless lending while keeping business logic flexible?

### Solution
Implement a **minimal Soroban smart contract** for collateral custody and loan records, with business logic (credit scoring, rates) off-chain.

### Structure

```
┌─────────────────────────────────────────────────────────────────┐
│              COLLATERALIZED LENDING PATTERN                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ON-CHAIN (Soroban Contract)                                   │
│  ┌────────────────────────────────────────────────────────────┐│
│  │                                                            ││
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  ││
│  │  │ deposit()│  │ borrow() │  │  repay() │  │liquidate()│  ││
│  │  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘  ││
│  │       │             │             │             │         ││
│  │       ▼             ▼             ▼             ▼         ││
│  │  ┌────────────────────────────────────────────────────┐   ││
│  │  │                   LOAN STATE                       │   ││
│  │  │  { collateral, borrowed, due_date, active }        │   ││
│  │  └────────────────────────────────────────────────────┘   ││
│  │                                                            ││
│  └────────────────────────────────────────────────────────────┘│
│                            ▲                                   │
│                            │ Events                            │
│                            ▼                                   │
│  OFF-CHAIN (Capital.ph Backend)                                │
│  ┌────────────────────────────────────────────────────────────┐│
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐ ││
│  │  │Credit Scoring│  │ Rate Engine  │  │ Collection Logic │ ││
│  │  │    (CMAP)    │  │ (Risk-based) │  │  (Reminders)     │ ││
│  │  └──────────────┘  └──────────────┘  └──────────────────┘ ││
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐ ││
│  │  │     KYC      │  │ Disbursement │  │   Reporting      │ ││
│  │  │  Verification│  │  (via EMI)   │  │   (AMLC/SEC)     │ ││
│  │  └──────────────┘  └──────────────┘  └──────────────────┘ ││
│  └────────────────────────────────────────────────────────────┘│
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Implementation Notes
- Contract stores only essential state (collateral, debt, due date)
- Business rules (LTV, rates) are parameters, not hardcoded
- Events emitted for all state changes (indexer consumes)
- Liquidation requires admin signature (prevents MEV attacks)

### Trade-offs
| Benefit | Cost |
|---------|------|
| Trustless collateral custody | Contract upgrade requires migration |
| Transparent loan records | Business logic changes need redeployment |
| Simple, auditable code | Limited on-chain flexibility |

---

## Pattern 3: KYC Federation

### Context
Users interact with multiple services (Capital.ph, Coins.ph, potentially others). Each service has KYC requirements. Users should not re-verify for every service.

### Problem
How do we share KYC verification status without sharing raw personal data?

### Solution
Use **SEP-12 KYC API** to federate verification status. Services query each other for "is this user verified?" without receiving underlying documents.

### Structure

```
┌─────────────────────────────────────────────────────────────────┐
│                   KYC FEDERATION PATTERN                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐                                              │
│  │     USER     │                                              │
│  │              │                                              │
│  │  Stellar     │                                              │
│  │  Account:    │                                              │
│  │  G1234...    │                                              │
│  └──────┬───────┘                                              │
│         │                                                       │
│         │ "I want to use Capital.ph"                           │
│         ▼                                                       │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                    CAPITAL.PH                             │  │
│  │                                                           │  │
│  │  1. Check: Is user KYC'd with Coins.ph?                  │  │
│  │     ┌─────────────────────────────────────────────────┐  │  │
│  │     │  GET /kyc?account=G1234...                      │  │  │
│  │     │  Host: api.coins.ph                             │  │  │
│  │     │                                                 │  │  │
│  │     │  Response: { "status": "verified",              │  │  │
│  │     │              "fields": ["name", "address"] }    │  │  │
│  │     └─────────────────────────────────────────────────┘  │  │
│  │                                                           │  │
│  │  2. If verified → Accept user (skip redundant KYC)       │  │
│  │                                                           │  │
│  │  3. If not verified → Redirect to Coins.ph KYC           │  │
│  │                                                           │  │
│  │  4. Enrich with CMAP credit data (separate query)        │  │
│  │                                                           │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  KEY INSIGHT: We know IF user is verified, not HOW            │
│  Personal data stays with the service that collected it       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Implementation Notes
- SEP-12 queries use Stellar account as identifier
- Cache verification status with TTL (e.g., 24 hours)
- Log all KYC federation queries for audit
- Fallback to direct KYC collection if federation fails

### Trade-offs
| Benefit | Cost |
|---------|------|
| Reduced friction for verified users | Dependency on partner SEP-12 APIs |
| Privacy preserved (no data sharing) | Must handle federation failures |
| Regulatory alignment (minimal data) | Verification may be stale |

---

## Pattern 4: Multi-Channel Disbursement

### Context
Loan disbursement must reach users through their preferred channel — e-wallet, bank account, or over-the-counter. Different users have different access.

### Problem
How do we support multiple disbursement channels without building custom integrations for each?

### Solution
Route disbursements through the **EMI partner's API**, which abstracts multiple destination types behind a single interface.

### Structure

```
┌─────────────────────────────────────────────────────────────────┐
│               MULTI-CHANNEL DISBURSEMENT PATTERN                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                    CAPITAL.PH BACKEND                     │  │
│  │                                                           │  │
│  │  Loan Approved → Disbursement Request                     │  │
│  │  {                                                        │  │
│  │    amount: 30000,                                         │  │
│  │    currency: "PHP",                                       │  │
│  │    destination_type: "ewallet" | "bank" | "otc",          │  │
│  │    destination_id: "09171234567" | "123456789" | null     │  │
│  │  }                                                        │  │
│  └─────────────────────────┬────────────────────────────────┘  │
│                            │                                   │
│                            ▼                                   │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                    EMI PARTNER API                        │  │
│  │                      (Coins.ph)                           │  │
│  │                                                           │  │
│  │  ┌─────────────────────────────────────────────────────┐ │  │
│  │  │              DISBURSEMENT ROUTER                    │ │  │
│  │  │                                                     │ │  │
│  │  │    ewallet ──▶ Credit Coins.ph wallet              │ │  │
│  │  │                                                     │ │  │
│  │  │    bank ─────▶ InstaPay/PESONet transfer           │ │  │
│  │  │                                                     │ │  │
│  │  │    otc ──────▶ Generate claim code for pickup      │ │  │
│  │  │               (7-Eleven, Cebuana, etc.)            │ │  │
│  │  │                                                     │ │  │
│  │  └─────────────────────────────────────────────────────┘ │  │
│  │                                                           │  │
│  │  Webhook: disbursement_completed / disbursement_failed    │  │
│  │                                                           │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Implementation Notes
- Abstract disbursement behind a single service interface
- Handle webhooks for completion/failure asynchronously
- Implement retry logic with exponential backoff
- Log all disbursement attempts with transaction IDs

### Trade-offs
| Benefit | Cost |
|---------|------|
| Single integration point | EMI partner API limitations |
| All channels supported | Transaction fees per channel |
| Built-in compliance | Dependent on partner coverage |

---

## Pattern 5: Event Sourcing for Loans

### Context
Lending involves complex state transitions (applied → approved → disbursed → repaying → completed/defaulted). Auditors and regulators need full history.

### Problem
How do we maintain complete loan history while enabling efficient queries?

### Solution
Use **event sourcing** for loan state. Every state change is an immutable event. Current state is derived from replaying events.

### Structure

```
┌─────────────────────────────────────────────────────────────────┐
│                  EVENT SOURCING PATTERN                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  EVENT STORE (Immutable, Append-Only)                          │
│  ┌────────────────────────────────────────────────────────────┐│
│  │  { id: 1, loan: L001, type: "LoanApplied",                 ││
│  │    data: { amount: 30000, tenor: 30 }, timestamp: ... }    ││
│  │  { id: 2, loan: L001, type: "KYCCompleted",                ││
│  │    data: { verified: true }, timestamp: ... }              ││
│  │  { id: 3, loan: L001, type: "CreditScored",                ││
│  │    data: { score: 720, limit: 50000 }, timestamp: ... }    ││
│  │  { id: 4, loan: L001, type: "LoanApproved",                ││
│  │    data: { rate: 5.0, approved_by: "sys" }, timestamp: ... }│
│  │  { id: 5, loan: L001, type: "CollateralDeposited",         ││
│  │    data: { amount: 37500, tx_hash: "abc..." }, timestamp: }││
│  │  { id: 6, loan: L001, type: "LoanDisbursed",               ││
│  │    data: { channel: "ewallet" }, timestamp: ... }          ││
│  │  { id: 7, loan: L001, type: "RepaymentReceived",           ││
│  │    data: { amount: 31500, remaining: 0 }, timestamp: ... } ││
│  │  { id: 8, loan: L001, type: "LoanCompleted",               ││
│  │    data: { collateral_released: true }, timestamp: ... }   ││
│  └────────────────────────────────────────────────────────────┘│
│                            │                                   │
│                            │ Projection                        │
│                            ▼                                   │
│  READ MODEL (Derived, Queryable)                               │
│  ┌────────────────────────────────────────────────────────────┐│
│  │  loans_current:                                            ││
│  │  { id: L001, status: "completed", amount: 30000,           ││
│  │    collateral: 0, disbursed_at: ..., completed_at: ... }   ││
│  │                                                            ││
│  │  loans_daily_summary:                                      ││
│  │  { date: 2026-04-07, applied: 45, approved: 38,            ││
│  │    disbursed: 35, completed: 12, defaulted: 1 }            ││
│  └────────────────────────────────────────────────────────────┘│
│                                                                 │
│  BENEFITS:                                                      │
│  • Complete audit trail (regulatory requirement)               │
│  • Time-travel queries ("What was the state on date X?")       │
│  • Multiple read models for different use cases                │
│  • Events can be replayed to rebuild projections               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Implementation Notes
- Events are immutable; corrections are new events ("LoanAmountCorrected")
- Build projections for common queries (loan status, daily summaries)
- Use CDC (Change Data Capture) for on-chain event integration
- Retain events per regulatory requirements (5 years)

### Trade-offs
| Benefit | Cost |
|---------|------|
| Complete audit trail | Storage grows over time |
| Flexible read models | Eventual consistency |
| Regulatory compliance | More complex than CRUD |

---

## Pattern Summary

| Pattern | Problem Solved | Key Technology |
|---------|---------------|----------------|
| Stellar Anchor Integration | Fiat on/off ramp | SEP-10, SEP-24, SEP-31 |
| Collateralized Lending Contract | Trustless collateral | Soroban |
| KYC Federation | Reduce re-verification | SEP-12 |
| Multi-Channel Disbursement | Reach all users | EMI Partner API |
| Event Sourcing for Loans | Audit & compliance | Event Store + Projections |

## References

- [Stellar SEP Index](https://github.com/stellar/stellar-protocol/tree/master/ecosystem)
- [Soroban Smart Contracts](https://soroban.stellar.org/docs)
- [Event Sourcing Pattern](https://martinfowler.com/eaaDev/EventSourcing.html)
- [CQRS Pattern](https://martinfowler.com/bliki/CQRS.html)
