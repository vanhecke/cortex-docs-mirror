---
description: >-
  Use the Threat Intel Agent to list, enrich, and update XTI indicators, and
  more.
tags:
  - cortex-xsiam
---

# Using XTI with Threat Intel Agent

Agentic Assistant Threat Intel (TI) Agent works with Extended Threat Intelligence (XTI) and Threat Intel Management (TIM).

* If you have XTI only enabled, the TI Agent reads from and writes to the XTI dataset. Only the actions listed below are supported.
* If you have both XTI and TIM enabled side-by-side:
  * The TI Agent reads from the XTI dataset. Only the actions listed below are supported.
  * The TI Agent writes to both XTI and TIM datasets. Only the actions listed below are supported for XTI.
* If you disable XTI, the TI Agent reads from and writes to the TIM dataset.

## TI Agent actions supported by XTI

The TI Agent can perform the following actions related to investigating XTI indicators and threat objects:

{% hint style="info" %}
TI agent reading from and writing to the XTI dataset supports the same indicator types that are supported by XTI:

* Domains
* File hashes (SHA-256 only)
* IP addresses (IPv4 only)
* URLs
{% endhint %}

| **Action**                                                              | **Description**                                                                                                                                                              | **Example prompt**                                                               |
| ----------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| Cortex - List Indicators                                                | Lists and describes indicators.                                                                                                                                              | Show me the most recent malicious IP indicators                                  |
| Cortex - List indicator relationships                                   | Lists indicator relationships, including the threat actors and malware families related to the indicator.                                                                    | Show me relationships with 183.132.45.96                                         |
| Cortex - Update Indicator                                               | Updates indicator fields.                                                                                                                                                    | Update IP 1.1.1.10 to verdict Benign                                             |
| <p>Enrich Domain</p><p>Enrich File</p><p>Enrich IP</p><p>Enrich URL</p> | <p>Provides detailed context and intelligence about a specific indicator from all available sources.</p><p><strong>Note</strong>: Enrich CVE is currently not supported.</p> | Show me information about 192.43.254.85                                          |
| Cortex - XTI Get Threat Actors                                          | Lists and describes threat actors.                                                                                                                                           | Show me information on Opaque Draco.                                             |
| Cortex - XTI Get Malware Families                                       | Lists and describes malware families.                                                                                                                                        | Show me information about the malware family VenomRAT.                           |
| Cortex - XTI Get Reports                                                | Lists and describes threat intel reports.                                                                                                                                    | <p>Show me reports about Opaque Draco.</p><p>Show me reports about VenomRAT.</p> |
| Cortex - XTI Get BTA Context                                            | Provides Behavioral Threat Analysis (BTA) information related to a specific case.                                                                                            | Show me the BTA information on case 3012.                                        |

**Related links**

For general information and best practices related to enabling and using Agentic Assistant chat, see [Agentic Assistant chat](../../agentic-assistant-chat).

<br>
