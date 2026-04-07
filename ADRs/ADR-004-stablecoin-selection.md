# ADR-004: Stablecoin Selection

## Status
**Accepted**

## Date
2026-04-07

## Context

Capital.ph requires a stablecoin for:
1. Cross-border remittance settlement
2. Collateral denomination for loans
3. Loan disbursement value preservation
4. Integration with Philippine fiat rails

We evaluated available stablecoins on the Stellar network:
- **USDC** — Circle's USD-backed stablecoin
- **XLM** — Stellar's native token (not a stablecoin, but used for fees)
- **AQUA** — Stellar ecosystem token (not suitable for our use case)
- **yUSDC/yXLM** — Yield-bearing variants (added complexity)

## Decision

**Capital.ph will use USDC (Circle) on Stellar as the primary settlement and collateral asset.**

## Rationale

### 1. Regulatory Standing

Circle (USDC issuer) maintains strong regulatory positioning:
- Regulated in the United States
- Regular attestations from Grant Thornton
- $32B+ market cap (second largest stablecoin)
- Active in regulatory discussions globally

For a Philippine fintech seeking ecosystem funding and regulatory approval, USDC provides the cleanest narrative.

### 2. Native Stellar Support

USDC is natively issued on Stellar (not bridged):

| Attribute | USDC on Stellar |
|-----------|-----------------|
| Issuer | Circle (official) |
| Asset Code | USDC |
| Trustline Required | Yes |
| Bridge Risk | None (native) |
| Liquidity | High (DEX and anchors) |

This eliminates bridge-related smart contract risk present with wrapped assets.

### 3. PHP Conversion Rails

Coins.ph (our target EMI partner) supports direct USDC ↔ PHP conversion:

```
OFW (Abroad)
    │
    ▼ USD
┌──────────┐
│  Circle  │ ──── USDC Mint ────▶ User Stellar Wallet
└──────────┘                              │
                                          │ USDC
                                          ▼
                               ┌──────────────────┐
                               │    Coins.ph      │
                               │  Stellar Anchor  │
                               └────────┬─────────┘
                                        │
                                        ▼ PHP
                               ┌──────────────────┐
                               │  Bank Account /  │
                               │  E-Wallet / Card │
                               └──────────────────┘
```

### 4. Collateral Stability

For microlending, collateral stability is critical:

| Collateral Type | Volatility Risk | Liquidation Complexity |
|-----------------|-----------------|------------------------|
| **USDC** | Minimal (USD peg) | Simple — no price oracle needed |
| XLM | High (crypto volatile) | Complex — requires price feeds |
| PHP Stablecoin | N/A (doesn't exist natively) | N/A |

By denominating loans in USDC, we avoid:
- Price oracle dependencies
- Sudden liquidation cascades from volatility
- Complex LTV recalculations

### 5. OFW Remittance Alignment

OFWs typically earn in foreign currencies (USD, AED, SAR, HKD) and remit to PHP. USDC as the settlement layer provides:

| Corridor | Typical Earnings | USDC Fit |
|----------|------------------|----------|
| USA → Philippines | USD | ✓ Native |
| UAE → Philippines | AED | ✓ Peg stable |
| Saudi → Philippines | SAR | ✓ Peg stable |
| Hong Kong → Philippines | HKD | ✓ Peg stable |

Most major OFW corridors have currencies pegged or stable against USD.

## Consequences

### Positive
- **No bridge risk** — Native Stellar USDC, not wrapped
- **Regulatory clarity** — Circle's compliant positioning
- **Stable collateral** — No price oracle needed
- **EMI integration** — Coins.ph supports USDC directly
- **OFW alignment** — USD is natural remittance denomination

### Negative
- **USD exposure** — PHP/USD fluctuation affects real value
- **Circle dependency** — Single issuer risk
- **Blacklisting capability** — Circle can freeze addresses
- **Trustline requirement** — Users must establish trustline

### Mitigations
- Monitor PHP/USD rates; consider PHP-denominated loan products later
- Design for potential multi-stablecoin support (future)
- Implement compliance processes to avoid blacklisting risk
- Handle trustline creation in onboarding UX

## Alternatives Considered

### XLM as Collateral
- **Rejected** — Too volatile for lending collateral
- Would require price oracles and frequent LTV checks
- Risk of cascade liquidations during market drops

### USDT on Stellar
- **Available** but less regulatory clarity than USDC
- Tether's reserve attestations less rigorous
- May consider as secondary option for liquidity

### PHP Stablecoin (Hypothetical)
- No native PHP stablecoin exists on Stellar
- Coins.ph could potentially issue one in the future
- Would simplify UX for Philippine users
- **Monitor** ecosystem for PHP stablecoin development

### Bridged Stablecoins (via Allbridge)
- Could bridge USDC from Ethereum/Polygon
- Adds bridge smart contract risk
- No clear benefit over native Stellar USDC
- **Rejected**

## Technical Implementation

### User Onboarding Flow

1. User creates Stellar wallet (or connects existing)
2. System creates USDC trustline on user's behalf
3. User deposits USDC (from exchange or on-ramp)
4. USDC is locked in lending contract
5. Loan disbursed via EMI partner (off-chain)

### Trustline Management

```rust
// Soroban contract initialization
fn initialize(
    env: Env,
    admin: Address,
    usdc_token: Address,  // Circle USDC contract on Stellar
    ltv_ratio: u32,
    interest_rate_bps: u32,
    loan_duration: u64,
) {
    // Store USDC token address for all operations
    env.storage().persistent().set(&USDC_TOKEN, &usdc_token);
    // ...
}
```

## References

- [Circle USDC on Stellar](https://www.circle.com/en/usdc/stellar)
- [Stellar USDC Asset](https://stellar.expert/explorer/public/asset/USDC-GA5ZSEJYB37JRC5AVCIA5MOP4RHTM335X2KGX3IHOJAPP5RE34K4KZVN)
- [Coins.ph Supported Assets](https://coins.ph)
