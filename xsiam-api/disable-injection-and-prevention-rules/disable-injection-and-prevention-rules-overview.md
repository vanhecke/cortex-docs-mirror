---
tags:
  - cortex-xsiam
---

# Disable Injection and Prevention Rules overview

The Disable Injection and Prevention Rules API lets you add and manage rules in Cortex XDR that define process-level exceptions, bypassing prevention modules and injection. These rules can be applied only to endpoints running Cortex XDR agent version 7.9 or later.

This API allows you to:

* Fetch existing Disable Injection and Prevention rules with filtering and pagination.
* Add new Disable Injection and Prevention rules to generate a temporary exception to bypass a process from prevention modules and injections.
* Disable existing rules by their IDs.

{% hint style="info" %}
**Required license:** In Cortex XSIAM Premium, Cortex XSIAM Enterprise, or Cortex XSIAM NG SIEM, requires the Cortex Cloud Posture Management add-on.
{% endhint %}
