# Capital.ph Architecture Principles

## Overview

These principles guide all architectural decisions for the Capital.ph platform. They reflect our mission to bridge OFW remittances with financial inclusion while operating within Philippine regulatory frameworks.

---

## Principle 1: Financial Inclusion First

### Statement
Every design decision should expand access to financial services for underserved Filipinos, not restrict it.

### Rationale
Our mission is to serve the 66% of Filipino adults who lack access to formal credit. Technical elegance means nothing if it creates barriers to adoption.

### Implications
- Prioritize mobile-first design (most users access via smartphone)
- Minimize transaction costs that reduce value for small loans
- Support multiple disbursement channels (e-wallet, bank, over-the-counter)
- Design for intermittent connectivity in rural areas
- Use familiar UX patterns for non-technical users

### Violations to Avoid
- Requiring desktop/laptop access for core functions
- Transaction fees that exceed 1% of loan value
- Wallet-only disbursement (excludes unbanked)
- Mandatory crypto wallet management by end users

---

## Principle 2: Regulatory Compliance by Design

### Statement
Compliance is not a feature to be added later — it is a foundational constraint that shapes the architecture from day one.

### Rationale
Operating in Philippine financial services requires alignment with BSP, SEC, AMLC, and NPC. Retrofitting compliance is expensive and risky. Building it in from the start is cheaper and safer.

### Implications
- KYC/AML checks are mandatory gates, not optional steps
- Data retention policies built into data models
- Audit trails for all financial transactions
- Privacy-by-design for personal data handling
- Clear regulatory ownership (EMI partner vs. Capital.ph)

### Violations to Avoid
- Storing KYC documents without encryption
- Processing transactions without identity verification
- "We'll add compliance later" thinking
- Sharing personal data without Data Sharing Agreements

---

## Principle 3: Partnership Over Build

### Statement
Where licensed infrastructure exists, partner with it rather than building our own.

### Rationale
Regulatory licenses (EMI, VASP) take 12-18 months and require significant capital. Partnering with licensed entities accelerates time to market while maintaining compliance.

### Implications
- Use Coins.ph for EMI/VASP functions rather than seeking our own license
- Leverage CMAP for credit bureau data rather than building proprietary scoring
- Integrate with existing payment rails (GCash, Maya) where beneficial
- Focus Capital.ph development on lending logic and user experience

### Violations to Avoid
- Building e-money infrastructure without license
- Creating proprietary credit bureau (regulatory requirement to use CMAP)
- Duplicating KYC when partner KYC suffices
- "Not invented here" syndrome

---

## Principle 4: Minimal Viable Blockchain

### Statement
Use blockchain only where it provides clear value — trustless custody, transparent settlement, immutable records. Keep everything else off-chain.

### Rationale
Blockchain adds complexity. Every function on-chain must justify its presence against the alternative of a simple database. The goal is user outcomes, not technology showcasing.

### Implications
- On-chain: Collateral custody, loan records, liquidation triggers
- Off-chain: Credit scoring, KYC, business logic, UI/UX
- Simple contracts (100-200 lines) over complex protocols
- No on-chain governance (unnecessary for our scale)
- No token issuance beyond USDC collateral

### Violations to Avoid
- "Blockchain everything" thinking
- Complex DeFi composability we don't need
- Proprietary tokens for basic functions
- On-chain credit scoring (privacy nightmare)

---

## Principle 5: User Experience Parity

### Statement
Using Capital.ph should feel as simple as using a traditional lending app. The blockchain should be invisible to end users.

### Rationale
Our users are not crypto natives. They are OFWs and their families seeking financial services. Exposing blockchain complexity creates friction that reduces adoption.

### Implications
- Abstract wallet management (custodial or smart account)
- Display PHP equivalents, not USDC amounts
- Handle trustlines automatically in onboarding
- No seed phrase management for basic users
- Error messages in plain language, not blockchain jargon

### Violations to Avoid
- Requiring users to understand gas fees
- Exposing transaction hashes in primary UI
- Forcing seed phrase backup for casual users
- Using crypto-native terminology (HODL, gas, etc.)

---

## Principle 6: Security in Depth

### Statement
Security is layered. No single control should be solely responsible for protecting user funds or data.

### Rationale
In financial services, security failures are catastrophic. Defense in depth ensures that compromise of one layer does not lead to total loss.

### Implications
- Multi-signature for high-value operations
- Separation of duties (no single admin with full control)
- Smart contract audits before mainnet deployment
- Rate limiting and anomaly detection
- Encrypted data at rest and in transit
- Regular penetration testing

### Violations to Avoid
- Single-key admin access to smart contracts
- Unaudited smart contract deployment
- Storing credentials in code or logs
- "Security through obscurity"

---

## Principle 7: Graceful Degradation

### Statement
When external dependencies fail, the system should degrade gracefully rather than fail catastrophically.

### Rationale
We depend on external services (Coins.ph, CMAP, Stellar network). These will occasionally have outages. Users should not lose funds or access during these periods.

### Implications
- Queue transactions during network outages for retry
- Cache credit data for reasonable periods
- Provide read-only mode when write operations fail
- Clear communication of service status to users
- Manual override procedures for critical operations

### Violations to Avoid
- Hard failures on any single dependency
- Lost transactions during outages
- Silent failures without user notification
- No fallback for critical paths

---

## Principle 8: Observable Operations

### Statement
Every system component should emit logs, metrics, and traces sufficient to understand its behavior in production.

### Rationale
You cannot fix what you cannot see. Production issues require rapid diagnosis. Comprehensive observability reduces mean time to resolution.

### Implications
- Structured logging with correlation IDs
- Real-time metrics dashboards
- Distributed tracing across services
- Alerting on anomalies and thresholds
- Smart contract event indexing

### Violations to Avoid
- Console.log-only logging
- No production monitoring
- Metrics without dashboards
- Alerts without runbooks

---

## Principle 9: Evolutionary Architecture

### Statement
Design for change. Today's decisions should not prevent tomorrow's evolution.

### Rationale
Requirements will change. Regulations will update. Technology will advance. The architecture must accommodate evolution without wholesale rewrites.

### Implications
- Modular components with clear interfaces
- API versioning from day one
- Database schema migration tooling
- Smart contract upgradeability patterns (or clear upgrade paths)
- Documentation of decisions (ADRs) for future context

### Violations to Avoid
- Monolithic designs that resist change
- Hard-coded business rules
- Unversioned APIs
- Undocumented architectural decisions

---

## Principle 10: Data Sovereignty

### Statement
User data belongs to users. Our role is stewardship, not ownership.

### Rationale
NPC regulations grant data subjects rights over their personal information. Beyond compliance, respecting data sovereignty builds user trust.

### Implications
- Clear data retention and deletion policies
- Data export capabilities for users
- Explicit consent for all data processing
- Minimal data collection (only what's needed)
- Data localization (Philippine residency for PII)

### Violations to Avoid
- Collecting data "just in case"
- Indefinite data retention
- No data deletion procedures
- Offshore storage of Philippine PII

---

## Application of Principles

When making architectural decisions:

1. **Identify which principles apply** — Most decisions touch multiple principles
2. **Acknowledge trade-offs** — Principles sometimes conflict; document the trade-off
3. **Record the decision** — Use ADRs to capture context and rationale
4. **Review periodically** — Principles may evolve as we learn

## References

- [TOGAF Architecture Principles](https://pubs.opengroup.org/architecture/togaf9-doc/arch/chap23.html)
- [Stellar Ecosystem Proposals (SEPs)](https://github.com/stellar/stellar-protocol/tree/master/ecosystem)
- [NPC Data Privacy Framework](https://www.privacy.gov.ph)
