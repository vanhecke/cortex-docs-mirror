---
description: Configure Broker VM data collector applets for Cortex Data Security.
tags:
  - cortex-data-security
---

# Broker VM data collector applets

To extend the capabilities of Cortex Data Security to your on-premise infrastructure, you use the Broker VM and a specialized application called an applet. The Broker VM is a virtual machine deployed within your local network that acts as a secure, local collector and gateway. It is essential for unifying and packaging data from your on-premise resources before sending them to Cortex Data Security.

{% hint style="info" icon="note-sticky" %}
**Note**

* For more information on the Broker VM, see [Broker VM](../../data-management/broker-vm).
* Your data is scanned on the Broker VM itself, and only the metadata and classification results are transmitted from the on-premise environment to Cortex Data Security.
{% endhint %}
