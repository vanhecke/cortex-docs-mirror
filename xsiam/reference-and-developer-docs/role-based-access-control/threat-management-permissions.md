---
description: Configure Detection Rules and Threat Intel permissions in Cortex XSIAM.
tags:
  - cortex-xsiam
---

# Threat Management permissions

Threat Management encompasses Detection rules and threat intelligence capabilities, providing security teams with tools to detect, investigate, and respond to threats.

{% hint style="warning" %}
### Caution

Threat Intelligence and Detection Rules are interconnected. To allow users to automatically create IOC detection rules from intelligence feeds, you must grant them View/Edit in Detection Rules. When users are reviewing IOC rules, they must have View access to Threat Intelligence to see the actual indicators the rule is matching against
{% endhint %}

For detailed access guidance, see:

* [Detection Rules permissions](threat-management-permissions/detection-rules-permissions)
* [Threat Intelligence permissions](threat-management-permissions/threat-intelligence-permissions)
