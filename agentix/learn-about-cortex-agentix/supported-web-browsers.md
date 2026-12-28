---
description: >-
  Review supported browser versions and HTTP/2 guidance for optimal Cortex
  AgentiX performance.
tags:
  - cortex-agentix
---

# Supported web browsers

Cortex AgentiX supports the following web browsers:

| Browser        | Version        |
| -------------- | -------------- |
| Chrome         | 95.x and later |
| Firefox        | 93.x and later |
| Safari         | 13.x and later |
| Microsoft Edge | 81.x and later |
| Prisma Browser | Latest version |

{% hint style="info" %}
Cortex AgentiX is optimized for best performance using the HTTPv2 protocol. If you are using a non-supported browser version or a network middleware that uses a protocol other than HTTPv2, you may experience slowness in loading and response times between the browser and the Cortex AgentiX service.

Consult with your browser or middleware vendor to see how to update the protocol.
{% endhint %}
