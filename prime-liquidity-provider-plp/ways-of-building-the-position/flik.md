# Flik Positions

{% hint style="warning" %}
**PRFI rewards on v2 deposits and borrows ended on 2 October 2026.** Locking pLP no longer activates them. Locked pLP still shares platform fees, and it can't be unlocked early. PrimeFi v3 is planned to use pLP again. See [Market Status](../../security/market-status.md).
{% endhint %}

{% hint style="warning" %}
Flik with **Borrow** as the source needs a new v2 loan, and v2 borrows are closed.
{% endhint %}


## **How it Works**

Imagine you have HYPE and want to enter the PRFI-HYPE pool. The traditional process for doing so is quite cumbersome.

Initially, you need to provide PRFI and HYPE in the correct ratios, which requires four separate transactions.

_**Fliking**_ simplifies this process by allowing you to complete it with a single click.

When you use _**Flik**_ with one of these assets, the system automatically converts it to HYPE behind the scenes. This HYPE is then combined with PRFI to create and lock the LP.

This feature is designed to give you increased flexibility with the protocol, making it easier and more efficient to earn and lock LP.

## **Methods for Building it**

You can select between 2 _Flik_ sources.

### **1.-Wallet**

PrimeFi enables you to _Flik_ using supported assets from your wallet.

<figure><img src="../../.gitbook/assets/image (117).png" alt=""><figcaption></figcaption></figure>

### **2.-Borrow**

Alternatively, if you have deposited collateral, you can borrow directly from the protocol.

<figure><img src="../../.gitbook/assets/image (118).png" alt=""><figcaption></figcaption></figure>

Be mindful of your Health Factor and liquidation risk before borrowing. The app may target a safety buffer when building the transaction, but prices, accrued interest, slippage, and state changes can reduce Health Factor. Review the projected and resulting position rather than relying on a guaranteed `1.1` floor.

The lock periods function the same way as in the manual pLP.
