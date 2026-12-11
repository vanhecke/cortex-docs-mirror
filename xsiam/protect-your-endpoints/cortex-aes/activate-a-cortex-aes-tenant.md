---
description: >-
  Activate the Cortex AES tenant that you receive with the standalone Agentic
  Endpoint Security (AES) license.
tags:
  - cortex-xsiam
---

# Activate a Cortex AES tenant

When you purchase the standalone Agentic Endpoint Security (AES) license, you receive a Cortex AES tenant, even if you already have a Cortex XSIAM tenant. You activate the Cortex AES tenant in Cortex Gateway. After activation, Cortex automatically provisions the AES module, which you access from inside your Cortex AES tenant. You can then set up the Cortex AES tenant or pair it with your Cortex XSIAM tenant.

{% hint style="warning" %}
#### Important

If you plan to pair the Cortex AES tenant with your Cortex XSIAM tenant, select the same Customer Support Portal (CSP) account and the same region as your Cortex XSIAM tenant when you activate. You can't change either one after activation.
{% endhint %}

## Activate the tenant

To activate the tenant, you need the standalone AES license and the Cortex AES activation email. For the prerequisites and steps, see [Activate Cortex AES tenant](https://app.gitbook.com/s/SqEFcjERpi4JSgB9LjVw/activate-a-tenant/activate-cortex-aes-tenant).

The region that you select also determines where AES module data is processed. If you select a region in the European Union, AES module data is processed in Germany. If you select any other region, it's processed in the United States. The AES module requires cross-region data transfer, because its data can be processed in a different region from your Cortex AES tenant.

## Next steps

* To manage the AES module from your Cortex AES tenant, [set up the Cortex AES tenant](set-up-a-cortex-aes-tenant).
* To manage the AES module from your Cortex XSIAM tenant, [pair the Cortex AES tenant with your Cortex XSIAM tenant](pair-cortex-aes-for-existing-cortex-xsiam-customers).
