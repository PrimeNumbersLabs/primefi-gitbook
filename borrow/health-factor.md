---
description: Safeguarding Your Investments from Liquidation
---

# Health Factor

{% hint style="warning" %}
**On v2, repaying is the way to raise your Health Factor.** New collateral can't be added, because deposits closed on 23 December 2026. Positions below 1 can still be liquidated. See [Loan Repayment](loan-repayment.md) and [Market Status](../security/market-status.md).
{% endhint %}


The Health Factor acts as a numerical measure of the security of your deposited assets in relation to your borrowed assets and their inherent value. A higher Health Factor indicates greater protection of your funds from potential liquidation.

<figure><img src="../.gitbook/assets/image (131).png" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
Should the Health Factor fall to 1 or below, it triggers a liquidation event. In such a scenario, up to 50% of your outstanding borrowing is repaid, and the collateral, along with a liquidation fee, is used to cover this repayment. The amount liquidated from your debt is then considered settled.
{% endhint %}

<figure><img src="../.gitbook/assets/image (62).png" alt="" width="303"><figcaption></figcaption></figure>

This factor is influenced by the liquidation threshold of your collateral in comparison to the value of your borrowed assets.

**Fluctuations in Health Factor** The Health Factor can fluctuate based on changes in the market value of your deposited assets.

Take, for instance, a situation where BTC is your collateral for a USDC loan. If the market value of BTC falls, the value of your collateral diminishes correspondingly. This decline in collateral value adversely affects your Health Factor, heightening the risk of your assets being liquidated.

Maintaining a robust Health Factor benefits your portfolio in two distinct ways:

1. It reduces the likelihood of liquidation, especially when using volatile assets as collateral, aligning with a low-risk investment strategy.
2. It enhances your capacity to borrow, allowing you to leverage more collateral, which is a strategy that entails higher risk.
