# Withdraw

{% hint style="info" %}
**Withdrawals are open on every v2 market.** You can withdraw up to the amount shown as **Available to withdraw now** in the app. More becomes available as loans are repaid. See [Market Status](../security/market-status.md).
{% endhint %}

## How to withdraw

1. Open the [app](https://app.primefi.xyz/markets) and choose the network where you deposited.
2. Find the asset and check **Available to withdraw now**.
3. Select **Withdraw** and enter an amount up to what is available.
4. Confirm the transaction in your wallet.

<div data-full-width="true"><figure><img src="../.gitbook/assets/image (103).png" alt=""><figcaption></figcaption></figure></div>

## If less is available than you deposited

Nearly all v2 liquidity is lent out, so withdrawals are paid as loans are repaid. You have two options:

* Withdraw what is available now, and withdraw the rest later in one or more transactions.
* Leave your deposit in place. It keeps earning interest and stays recorded on-chain.

We will cover every v2 deposit before PrimeFi v3 launches, including the interest earned up to the day you withdraw.

## If you also have a loan

You can withdraw collateral that is not needed to keep your position valid. The contract recalculates the position with on-chain prices and blocks a withdrawal that would make your Health Factor invalid. To withdraw more, repay part of the loan first. See [Loan Repayment](../borrow/loan-repayment.md).

## Why a withdrawal can fail

* The amount is higher than the liquidity available when the transaction runs. Someone else may have withdrawn first.
* Prices moved, and the withdrawal would now make your Health Factor invalid.
* Your wallet doesn't hold enough of the network's token to pay for gas.

The numbers in the app are estimates, and the contract makes the final check when the transaction runs.

<figure><img src="../.gitbook/assets/image (67).png" alt="" width="303"><figcaption></figcaption></figure>
