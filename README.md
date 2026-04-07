# Capital.ph - Stellar Blockchain Lending Platform

## Overview

Capital.ph is a fintech platform designed to bridge **OFW (Overseas Filipino Worker) remittances** with **microlending services** for Filipino families. By leveraging the Stellar blockchain network, we enable instant, low-cost cross-border money transfers that can be seamlessly converted into collateralized microloans.

![Idea1](capitalPH-seedIn.png)

## Vision

**"From Remittance to Financial Inclusion"**

Every year, OFWs send over $37 billion back to the Philippines — the 3rd largest remittance corridor globally. Yet most of this money flows through expensive traditional channels, and recipients have limited access to formal credit. Capital.ph closes this gap by:

1. **Reducing remittance costs** via Stellar's near-zero transaction fees
2. **Converting remittances into financial tools** through collateralized lending
3. **Building credit history** for the underbanked Filipino population

## Architecture Summary

![High Level Architecture](Diagrams/capital-ph-stellar.svg)

## Repository Structure

### ADRs
Architecture Decision Records documenting key platform decisions:

- [ADR-001: Blockchain Platform Selection](./ADRs/ADR-001-blockchain-platform-selection.md)
- [ADR-002: EMI Partnership Strategy](./ADRs/ADR-002-emi-partnership-strategy.md)
- [ADR-003: Smart Contract Approach](./ADRs/ADR-003-smart-contract-approach.md)
- [ADR-004: Stablecoin Selection](./ADRs/ADR-004-stablecoin-selection.md)
- [ADR-005: KYC / AML Integration](./ADRs/ADR-005-kyc-aml-integration.md)

### Principles
Core architecture principles that guide platform design:

- [Architecture Principles](./Principles/PRINCIPLES.md)

### Patterns
Reusable solution and integration patterns used across the platform:

- [Architecture Patterns](./Patterns/PATTERNS.md)

### Diagrams
Visual reference materials for the platform architecture and flows:

- [Solution Architecture](./Diagrams/solution-architecture.svg)
- [Lending Flow](./Diagrams/lending-flow.svg)
- [OFW Remittance Flow](./Diagrams/ofw-remittance-flow.svg)
- [Component Diagram](./Diagrams/component-diagram.svg)

## Other Assets

- [Investor Pitch Deck](./Pitch_Deck.pptx)
- [Project README](./README.md)

## Key Metrics

| Metric | Value |
|--------|-------|
| Target Market | Philippines (107M population) |
| Remittance Inflow | $37B annually |
| Unbanked Population | ~66% of adults |
| Transaction Speed | 3-5 seconds (Stellar) |
| Transaction Cost | ~$0.00001 per transaction |
| Initial Loan Size | ₱5,000 - ₱50,000 |
| Loan Tenor | 4-6 weeks |
| Target LTV | 80% |

## Regulatory Alignment

Capital.ph operates within Philippine regulatory frameworks:

- **BSP**: EMI partnership (not direct license holder)
- **SEC**: Lending Company Registration
- **AMLC**: KYC/AML compliance via CMAP integration
- **NPC**: Data Privacy Act compliance

## Technology Stack

| Layer | Technology |
|-------|------------|
| Blockchain | Stellar Network |
| Smart Contracts | Soroban (Rust) |
| Stablecoin | USDC (Circle) |
| EMI Partner | Coins.ph (DCPAY) |
| KYC Provider | CMAP + In-house |
| Frontend | React / React Native |
| Backend | Node.js / Python |

## Team

Capital.ph is founded by experienced fintech operators with deep roots in the Philippine market:

- **Damian Hartzheim** - Co-founder, Operations
- **Jan** - Co-founder, Technology
- **[Additional team members]**

## Funding Request

We are seeking **$150K - $500K** in ecosystem funding from the Stellar Development Foundation to:

1. Complete Soroban smart contract development
2. Integrate with Coins.ph EMI infrastructure
3. Launch pilot program in Metro Manila
4. Scale to OFW corridors (HK, UAE, Saudi Arabia)

## Contact

- **Website**: [sbv.one]
- **Email**: [hello@sbv.one]
- **Stellar Community**: [Discord/Forum handle]

---

*This documentation package was prepared for the Stellar Community Fund (SCF) and Stellar Enterprise Fund application.*
