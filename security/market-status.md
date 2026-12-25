---
description: Current operating status of PrimeFi lending markets.
---

# Market Status

{% hint style="warning" %}
**PrimeFi v2 is withdraw-only on Base, HyperEVM and XDC.** New deposits and borrows closed on 23 December 2026. Withdrawals, repayments and liquidations keep working.
{% endhint %}

**Last updated:** 25 December 2026

| Network | Withdraw | Repay | Liquidations | New deposits | New borrows |
| --- | --- | --- | --- | --- | --- |
| **Base** | Open, up to available liquidity | Open | Open | Closed | Closed |
| **HyperEVM** | Open, up to available liquidity | Open | Open | Closed | Closed |
| **XDC** | Open, up to available liquidity | Open | Open | Closed | Closed |

PrimeFi v3 is on testnet. See [PrimeFi v3 Testnets](../primefi-v3-testnets/README.md).

## What happens next

| When | What |
| --- | --- |
| **Now** | v2 is withdraw-only. Every repayment stays in the pool for depositors instead of being borrowed again. |
| **Before v3 launches** | Every v2 deposit is covered, including the interest it has earned up to the day you withdraw. v3 does not launch until v2 depositors are covered. |
| **March 2027 (planned)** | PrimeFi v3 opens, built on Aave v3.7, with supply and borrow caps on every market, multisig and timelock admin, and hardened price oracles. |

v2 was hit by bad debt and exploits, and nearly all of its liquidity is lent out. The full explanation is in the [announcement of 23 December 2026](https://medium.primenumbers.xyz/primefi-is-moving-to-v3-and-coming-back-stronger-63ec4e55567b).

## If you deposited on v2

* You can withdraw at any time, up to what is available. Each market in the [app](https://app.primefi.xyz/markets) shows **Available to withdraw now**.
* More becomes available as loans are repaid. You don't have to wait for March.
* Your deposit keeps earning interest until you withdraw it. Deposit rates are capped at 15% APY on every v2 market. See [Interest Rate Model](../borrow/interest-rate-model.md).
* You don't need to do anything. Your deposit stays recorded on-chain.

See [Withdraw](../lend/withdraw.md) for the steps.

## If you borrowed on v2

* You can repay at any time, in full or in part. See [Loan Repayment](../borrow/loan-repayment.md).
* New borrows are closed and new collateral can't be added, so repaying is the way to raise your [Health Factor](../borrow/health-factor.md).
* Positions with a Health Factor below 1 can still be liquidated.

## Rewards

PRFI rewards on v2 deposits and borrows ended on 2 October 2026. PRFI you already earned keeps vesting, and you can still claim it. See [Vesting](../prime-liquidity-provider-plp/tabs/vesting.md).

## Verify it on-chain

Every v2 reserve was frozen with `freezeReserve`. A frozen reserve rejects deposits and borrows and still accepts withdrawals, repayments and liquidations. These are the transactions:

* **Base:** [USDC](https://basescan.org/tx/0x55582e2a6e1a26624f59bea46fe975242bad7fb141b2b9f937eade15377565c3) · [WETH](https://basescan.org/tx/0x2dcda83d27e6bcb81e60393ed9bf2d8b007e59ec521b24451e0e2b9c1049a220) · [cbBTC](https://basescan.org/tx/0xbe745c350416531ecc6192b3eac77052ad8a98d00eba52339e0400082605621c) · [PRFI](https://basescan.org/tx/0xde8b87aada8bc19131bba86df82e4863b4c4ff573acd3a2ac956b5c34b677d61) · [psXDC](https://basescan.org/tx/0xddc550fee4ae0209a4e975f57d464f1c452defb1fd9cc063e0223c1b98470310)
* **HyperEVM:** [USDC](https://hyperevmscan.io/tx/0x16719e5ccfc60695ba6eb05265c7bf0440b5007a7159314ec80f5a11d160abec) · [USD₮0](https://hyperevmscan.io/tx/0x0a77169674fba0d61c55c7f1c31086537dd15acedb4a2a97e415b56cc4cbf444) · [WHYPE](https://hyperevmscan.io/tx/0xf88afa30a6563d09f5bf1db768db1f2e73db7e28dfbc0e357aca607c61c2e5d5) · [UETH](https://hyperevmscan.io/tx/0xb9ec7a9ed2460c8a9cc2df1c672a1392d5ba46fe6b9085e32e7ecdcc2cf1a033) · [UBTC](https://hyperevmscan.io/tx/0x90e76f8f464efea010ced41578fb151d35e285894ddb58dd1eccb0e450c1b3cf) · [PRFI](https://hyperevmscan.io/tx/0x6080736e0bb91f21965770110228bd5445f2a1e5950c47b5441712b658239163) · [psXDC](https://hyperevmscan.io/tx/0x40fcf6264ef536bd00687968a8091a5ad6c1363c63e0ac5f32ad7c90296e2b50)
* **XDC:** [USDC](https://xdcscan.com/tx/0x8a00d46b53b2bb4b892c356404605256d954812b8ed451271f2ef38a8a5cdd5b) · [USDT](https://xdcscan.com/tx/0xfb3088d058e7accd3cd67db8d3a4754404c93533a5c41c4bd9d5703de73bf622) · [WXDC](https://xdcscan.com/tx/0xb5d6fe43f189e4e1884e92e0d8c8d5a07401ed57911a2e42f5d1359cbbcddb4b) · [PRFI](https://xdcscan.com/tx/0xd2249d63e0d4c088a98a57a4dd799fefb84f35b23d7bb3d37f24054a00e68032) · [psXDC](https://xdcscan.com/tx/0x27c6127c357ee6741bcbf7177aba82e33d515ea1bc55e5fbb37ef63cb510faed)

## Safety guidance

Use only the official PrimeFi application and [published contract addresses](../smart-contracts-addresses/README.md). Nobody from PrimeFi will ask you for a seed phrase or private key, or for a payment to release your deposit. Ignore anyone who does.
