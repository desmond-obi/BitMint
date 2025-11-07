# **BitMint Protocol**

**Turn idle Bitcoin into productive capital through over-collateralized on-chain lending.**
BitMint allows BTC holders to unlock liquidity without selling their Bitcoin. By locking Bitcoin-backed collateral and minting synthetic stable assets against it, users maintain full BTC upside exposure while gaining spendable liquidity.

---

## **Overview**

BitMint is a Bitcoin-secured lending protocol deployed on the Stacks blockchain. Users deposit BTC-pegged collateral and receive a stablecoin loan position backed by over-collateralization. Liquidation protection ensures system solvency while enabling trust-minimized issuance and settlement anchored to Bitcoin finality.

**TL;DR**

1. Lock BTC-derived collateral
2. Mint stablecoins proportional to collateral value
3. Retain BTC exposure while accessing liquidity
4. Settlement and enforcement secured by Bitcoin via Stacks L1 finality

---

## **Key Features**

| Feature                                 | Description                                                                                           |
| --------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| **Over-Collateralized Loans**           | Loans are issued only if collateral value exceeds protocol-defined safety thresholds.                 |
| **On-Chain Price Oracle**               | The protocol uses validated price feeds to track collateral valuation in real time.                   |
| **Liquidation Safety Mechanism**        | Positions falling below the liquidation threshold are trustlessly liquidated to maintain solvency.    |
| **Multi-Asset Collateral (Extensible)** | Default accepted: BTC & STX. Designed to support additional collateral types.                         |
| **Configurable Protocol Parameters**    | Collateral ratio, liquidation threshold, and fee rates are upgrade-controlled by contract governance. |

---

## **System Architecture**

```
+-------------------------+
|       Users             |
+-------------------------+
            |
            | deposit collateral / request loan / repay
            v
+--------------------------+        +----------------------------+
|    BitMint Core Contract |<------>|     Price Oracle Registry |
+--------------------------+        +----------------------------+
            |                                  |
            | maintains loan states            | updates collateral pricing
            v                                  v
+--------------------------+        +----------------------------+
|  Loan Registry (maps)    |        |  collateral-prices (map)  |
+--------------------------+        +----------------------------+
```

The contract operates autonomously. Governance actions (e.g., updating collateral ratio or price feed) require administrator authorization.

---

## **Contract Architecture**

| Component                   | Purpose                                                                                                              |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| **Global Variables**        | Maintain platform configuration and system statistics.                                                               |
| **`loans` Map**             | Stores all loan records including borrower, collateral, status, and repayment details.                               |
| **`user-loans` Map**        | Tracks active loan IDs per borrower.                                                                                 |
| **`collateral-prices` Map** | Oracle-provided collateral price registry.                                                                           |
| **Public Functions**        | User and administrative entry points (initialize, deposit collateral, request loan, repay loan, update price, etc.). |
| **Private Helpers**         | Interest calculation, collateral ratio computation, liquidation checks, and internal validation logic.               |

---

## **Core Workflow**

### 1. **Deposit Collateral**

Users deposit BTC-pegged collateral tracked on Stacks.

```
(deposit-collateral amount)
```

### 2. **Open Loan Position**

Loan issuance is contingent on sufficient collateral value vs. the protocol’s minimum collateral ratio.

```
(request-loan collateral loan-amount)
```

### 3. **Maintain Health**

The protocol periodically checks collateralization relative to price feed data.

### 4. **Repay & Unlock Collateral**

When the loan principal + accrued interest is repaid, collateral is unlocked and returned.

```
(repay-loan loan-id amount)
```

### 5. **Liquidation Trigger**

If a loan’s collateral ratio drops below `liquidation-threshold`, the position is liquidated to preserve system solvency.

---

## **Key Parameters**

| Variable                   | Description                              | Default |
| -------------------------- | ---------------------------------------- | ------- |
| `minimum-collateral-ratio` | Required collateralization (%) to borrow | `150%`  |
| `liquidation-threshold`    | Ratio (%) that triggers liquidation      | `120%`  |
| `platform-fee-rate`        | Lending protocol fee rate                | `1%`    |

---

## **Security Considerations**

* Collateralization math is deterministic and enforced in-contract.
* Liquidation events are objective and price-feed driven.
* Admin privileges are limited to adjusting protocol configuration and updating price feed data.
* External oracle feeds should be carefully secured and reviewed.

---

## **Future Extensions**

* Multi-oracle aggregation and redundancy safeguards.
* Integration with wrapped BTC vaulting bridges.
* Expansion of collateral asset support (protocol-governed).
* Automated liquidation auction module.

---

## **License**

Open-source under an MIT-compatible license (specify if different).

---

If you'd like, I can now:

✅ Generate **API documentation**
✅ Rewrite this as **GitHub README + Docs folder**
✅ Add a **system diagram SVG**
✅ Produce a **whitepaper-grade protocol specification**
