---
description: Recent additions and improvements to the PrimeFi app.
---

# What's new

A roundup of the latest user-facing changes in the PrimeFi app.

### December 2026: v2 is withdraw-only, v3 is planned for March 2027

Since 23 December 2026, PrimeFi v2 on Base, HyperEVM and XDC accepts withdrawals, repayments and liquidations, and no new deposits or borrows. Every repayment now stays in the pool for depositors.

**We will cover every v2 deposit before PrimeFi v3 launches.** v3 is planned for March 2027.

* [Market Status](security/market-status.md): what works today, and what happens next
* [Withdraw](lend/withdraw.md) and [Loan Repayment](borrow/loan-repayment.md): the steps
* [Read the announcement](https://medium.primenumbers.xyz/primefi-is-moving-to-v3-and-coming-back-stronger-63ec4e55567b)

### December 2026: deposit rates capped at 15% APY

Deposit rates are capped at 15% APY on every v2 market: on XDC since September 2026, and on Base and HyperEVM since 17 December 2026. See [Interest Rate Model](borrow/interest-rate-model.md).

### October 2026: PRFI rewards on v2 ended

PRFI rewards on v2 deposits and borrows ended on 2 October 2026. PRFI you already earned keeps vesting, and you can still claim it. See [Vesting](prime-liquidity-provider-plp/tabs/vesting.md).

### PrimeFi v3 on testnet

**PrimeFi v3**, built on Aave v3.7, is live on five testnets: Base Sepolia, Ethereum Sepolia, Arbitrum Sepolia, XDC Apothem and HyperEVM testnet. Open [beta.primefi.xyz](https://beta.primefi.xyz/), mint free test tokens with **Get test tokens**, and try E-Mode, Multiply, pLP locks and PRFI rewards that are earned and claimed on each chain. Found something? Use the **Feedback** tab. See [PrimeFi v3 Testnets](primefi-v3-testnets/README.md).

## Earlier updates

These features shipped before v2 became withdraw-only.

### psXDC markets on Base and HyperEVM

**psXDC** — PrimeStaking's liquid-staking XDC token — is configured as a reserve on the **Base** and **HyperEVM** v2 markets, in addition to XDC. It moves between chains as a LayerZero OFT and is configured with 20% LTV on Base and HyperEVM. See [PrimeStakedXDC (psXDC)](liquid-staking-tokens/primestakedxdc-psxdc.md) for current mechanics, risks, and addresses.

### Single-signature "Claim All" for PRFI NFTs

On the PRFI NFT staking screen, **Claim All** now batches every claimable NFT into a **single transaction** (via the Multicall3 aggregator) instead of one wallet prompt per NFT. Claimable amounts are also shown accurately.

### Personalized pLP emissions view

The pLP **Boost & Locks** tab now shows:

* a personalized **"Your PRFI / day"** column in the per-market emissions table, based on your actual position, and
* a **"Rewards earned to date"** lifetime card summarizing your cumulative PRFI.

These build on the corrected single-global-budget emissions model — see [Maximum APR by asset](prime-liquidity-provider-plp/maximum-apr-by-asset.md) and the [Boost & Locks tab](prime-liquidity-provider-plp/tabs/boost.md).

### Network-first onboarding

New users get a **network-first market chooser**: pick a network, and the app switches (and adds) the chain for you.
