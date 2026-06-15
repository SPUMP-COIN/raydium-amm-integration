# Liquidity & External Program Integration

## Overview

The **Scotty Pumpkin (SPUMP)** project utilizes Solana DeFi infrastructure to enable decentralized trading and liquidity provisioning.

Liquidity for SPUMP is provided through **Raydium AMM**, allowing permissionless swaps and on-chain price discovery.

---

## Token & Pool Details

* **Token:** Scotty Pumpkin (SPUMP)
* **Mint Address:** AKdCsQHoLKCpu3n2QcMS3BK8vQTWDcSDpujLr8UjeyNT
* **Liquidity Pair:** SPUMP / USDC
* **Pool Address:** 2gkymgcngo7ZVJD4899cHkJ1B91fkHv3ZnohCuxsU67n

---

## Raydium AMM Integration

Raydium is a decentralized automated market maker (AMM) on Solana that enables:

* Token swaps
* Liquidity pool creation
* LP token issuance
* Integration with OpenBook order book

### Program Details

* **Program Name:** Raydium AMM
* **Network:** Solana Mainnet
* **Program ID:** `675kPX9MHTjS2zt1qfr1NYHuzeLXfQM9H24wFSUt1Mp8`
* **Official Repository:** https://github.com/raydium-io/raydium-amm

---

## Liquidity Pool (SPUMP / USDC)

The SPUMP/USDC pool enables:

* Swapping between SPUMP and USDC
* Providing liquidity to earn fees
* Decentralized price discovery

### Core Mechanics

* **Initial Liquidity:** Provided by the project
* **LP Tokens:** Represent user share in the pool
* **Fees:** Distributed to liquidity providers

---

## Supported Operations

### Add Liquidity

Users deposit SPUMP and USDC to receive LP tokens.

### Remove Liquidity

LP tokens are burned to withdraw underlying assets.

### Swap

Users can trade SPUMP ↔ USDC using the AMM pool.

---

## External Dependency Disclaimer

Raydium is a **third-party Solana program**.

* Not owned or controlled by Scotty Pumpkin
* All smart contract execution is handled by Raydium
* This project only interacts with the deployed program

---

## Risk Notice

Users should be aware of:

* Impermanent loss
* Market volatility
* Smart contract risks

Always perform your own research before interacting with DeFi protocols.

---

## Conclusion

By leveraging Raydium AMM, **Scotty Pumpkin (SPUMP)** ensures:

* Decentralized liquidity
* Permissionless trading
* Integration with the Solana DeFi ecosystem

---
