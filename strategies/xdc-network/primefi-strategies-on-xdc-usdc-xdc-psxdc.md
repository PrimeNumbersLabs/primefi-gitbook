# PrimeFi Strategies on XDC (USDC, XDC, psXDC)

{% hint style="warning" %}
**These strategies can't be started on v2 today, because they need new deposits or borrows.** PrimeFi v2 has been withdraw-only since 23 December 2026. Deposits and borrows open again with PrimeFi v3, planned for March 2027. See [Market Status](../../security/market-status.md).
{% endhint %}


> ⚠️ **Important Disclaimer – Not Financial Advice**\
> The content in this section is for **informational and educational purposes only**.\
> Nothing here is investment, trading, legal, tax, or financial advice.\
> Using leverage, borrowing, liquid staking, or DeFi protocols can result in **partial or total loss of funds**.\
> Always do your own research and consult qualified professionals before making financial decisions.

This strategy section focuses on using **PrimeFi** (`app.primefi.xyz`) on the **XDC Network** with three core assets:

* **XDC** – Native, volatile token of the XDC blockchain.
* **psXDC** – Liquid‑staked XDC (from PrimeStaking) that accrues staking rewards from masternodes.
* **USDC** – USD‑pegged stablecoin used for collateral, borrowing, and treasury management.

We group strategies into three risk buckets:

1. **Conservative** – No leverage, no liquidation risk.
2. **Moderate** – Borrowing without recursive leverage.
3. **Aggressive** – Leveraged looping strategies (advanced, high risk).

These are **conceptual playbooks**, not recommendations.
