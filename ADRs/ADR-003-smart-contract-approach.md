# ADR-003: Smart Contract Approach

## Status
**Accepted**

## Date
2026-04-07

## Context

Capital.ph requires on-chain logic to manage the lending lifecycle:
1. **Collateral deposits** — Users lock USDC as collateral
2. **Loan issuance** — System disburses loans against collateral
3. **Repayment tracking** — Monitor and process repayments
4. **Liquidation** — Seize collateral on default

We must decide:
- Which smart contract platform to use
- How complex the on-chain logic should be
- What should remain off-chain

## Decision

**We will implement a minimal Soroban smart contract on Stellar for collateral management, with lending business logic primarily off-chain.**

## Rationale

### 1. Soroban is Production-Ready

Stellar's Soroban smart contract platform reached mainnet stability in 2024 and now supports:
- Rust-based smart contracts
- Native Stellar asset integration (USDC)
- Built-in authentication via Stellar accounts
- Predictable, low execution costs

### 2. Minimal On-Chain, Maximum Control

We deliberately keep the smart contract simple:

| Function | Location | Rationale |
|----------|----------|-----------|
| Collateral locking | **On-chain** | Trustless custody |
| Collateral release | **On-chain** | Trustless release on repayment |
| Liquidation trigger | **On-chain** | Transparent default handling |
| Loan terms (rate, tenor) | **Off-chain** | Flexibility to adjust |
| Credit scoring | **Off-chain** | Proprietary logic, CMAP integration |
| KYC verification | **Off-chain** | Regulatory requirement |
| Disbursement | **Off-chain** | Via EMI partner API |

**Benefits of this split:**
- Simpler contract = smaller attack surface
- Easier to audit (100-200 lines vs 1000+)
- Business logic can evolve without contract upgrades
- Regulatory compliance remains in our control

### 3. Contract Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                   SOROBAN CONTRACT: CapitalPHLending            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  STATE                                                          │
│  ┌────────────────────────────────────────────────────────────┐│
│  │  loans: Map<Address, Loan>                                 ││
│  │  ┌──────────────────────────────────────────────────────┐  ││
│  │  │  Loan {                                              │  ││
│  │  │    collateral: u128,    // USDC amount locked        │  ││
│  │  │    borrowed: u128,      // USDC amount borrowed      │  ││
│  │  │    due_date: u64,       // Unix timestamp            │  ││
│  │  │    active: bool,        // Loan status               │  ││
│  │  │  }                                                   │  ││
│  │  └──────────────────────────────────────────────────────┘  ││
│  │  admin: Address            // Contract administrator       ││
│  │  usdc_token: Address       // USDC token contract          ││
│  │  ltv_ratio: u32            // Loan-to-value (e.g., 80%)    ││
│  │  interest_rate_bps: u32    // Interest in basis points     ││
│  │  loan_duration: u64        // Default loan duration        ││
│  └────────────────────────────────────────────────────────────┘│
│                                                                 │
│  FUNCTIONS                                                      │
│  ┌────────────────────────────────────────────────────────────┐│
│  │  deposit(amount: u128)                                     ││
│  │    → Transfers USDC from user to contract                  ││
│  │    → Updates user's collateral balance                     ││
│  │                                                            ││
│  │  borrow(amount: u128)                                      ││
│  │    → Validates amount against LTV                          ││
│  │    → Records loan terms                                    ││
│  │    → Transfers USDC to user                                ││
│  │                                                            ││
│  │  repay()                                                   ││
│  │    → Calculates principal + interest                       ││
│  │    → Transfers repayment from user                         ││
│  │    → Releases collateral                                   ││
│  │                                                            ││
│  │  liquidate(borrower: Address) [admin only]                 ││
│  │    → Validates loan is past due                            ││
│  │    → Transfers collateral to admin/treasury                ││
│  │    → Marks loan as closed                                  ││
│  │                                                            ││
│  │  get_loan(user: Address) → Loan                            ││
│  │    → Read-only view of user's loan status                  ││
│  └────────────────────────────────────────────────────────────┘│
│                                                                 │
│  EVENTS                                                         │
│  ┌────────────────────────────────────────────────────────────┐│
│  │  Deposited { user, amount }                                ││
│  │  Borrowed { user, amount, due_date }                       ││
│  │  Repaid { user, principal, interest }                      ││
│  │  Liquidated { user, collateral_seized }                    ││
│  └────────────────────────────────────────────────────────────┘│
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 4. Security Considerations

| Risk | Mitigation |
|------|------------|
| Reentrancy | Soroban's linear type system prevents reentrancy |
| Integer overflow | Rust's checked arithmetic by default |
| Admin key compromise | Multi-sig admin (future enhancement) |
| Oracle manipulation | No external price oracles needed (USDC-denominated) |
| Contract upgrade | Immutable; deploy new version if needed |

### 5. Audit Strategy

Given Soroban's smaller audit ecosystem:
- Keep contract under 300 lines
- Engage Stellar-experienced auditors (OtterSec, Halborn)
- Run comprehensive fuzzing tests
- Participate in Stellar's bug bounty program

## Alternatives Considered

### Full On-Chain Lending Protocol
- **Rejected** — Complexity increases attack surface
- Credit scoring and KYC cannot be on-chain
- Regulatory requirements need off-chain handling

### Pure Off-Chain (No Smart Contract)
- **Rejected** — Loses trustless collateral custody
- Users must trust Capital.ph to hold their funds
- No transparent liquidation mechanism

### EVM Contract on Polygon (via Allbridge)
- **Considered** — Stellar's Allbridge connects to Polygon
- Could deploy Solidity contract and bridge assets
- **Rejected** — Adds complexity without clear benefit
- May reconsider if Soroban proves insufficient

## Consequences

### Positive
- **Simple, auditable contract** — ~150-200 lines
- **Trustless collateral custody** — Users don't need to trust us
- **Transparent liquidation** — On-chain, verifiable
- **Low execution costs** — Stellar's predictable fees
- **Native USDC integration** — No bridge risk

### Negative
- **Soroban maturity** — Newer than Solidity ecosystem
- **Limited composability** — Can't easily plug into DeFi protocols
- **Fewer auditors** — Must plan audit engagement early

### Mitigations
- Engage auditors during development, not after
- Build comprehensive test suite with fuzzing
- Start with conservative parameters (lower LTV, shorter tenor)
- Monitor Soroban ecosystem development

## Implementation Phases

| Phase | Scope | Timeline |
|-------|-------|----------|
| 1 | Core contract (deposit, borrow, repay) | 2 weeks |
| 2 | Liquidation logic | 1 week |
| 3 | Test suite and fuzzing | 2 weeks |
| 4 | Testnet deployment | 1 week |
| 5 | Security audit | 4-6 weeks |
| 6 | Mainnet deployment | 1 week |

## References

- [Soroban Documentation](https://soroban.stellar.org/docs)
- [Soroban Token Interface](https://soroban.stellar.org/docs/reference/interfaces/token-interface)
- [Stellar Smart Contract Security](https://stellar.org/developers/security)
