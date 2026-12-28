---
description: >-
  Track progress toward an Application Security goal, such as eliminating
  exposed secrets, by a target date.
tags:
  - cortex-cloud
  - appsec
---

# AppSec initiatives

An AppSec initiative is a case you create to track progress toward a pre-defined Application Security goal, such as eliminating exposed secrets or remediating vulnerable open-source packages. You define the initiative with a filter and a target date. The initiative holds every issue that matches the filter, up to 10,000 Application Security issues, and keeps adding new matching issues as the scanners find them.

Cortex Cloud takes regular snapshots of the initiative. The snapshots show how many issues were resolved and how many were added over time. From them you can tell whether the risk is shrinking, and whether the initiative will reach its target date.

Use an AppSec initiative when one type of risk is spread across many repositories or applications, and you need to show progress against a deadline. For example: remove every exposed secret from the repositories of one business application by the end of the quarter.

**Recommended**: Use an initiative together with prevention to address a risk type end to end. The initiative helps you remediate risk that already exists in your code, while an AppSec policy blocks the same risk in new code. The initiative's issues get resolved, and new issues of the same risk stop being added.

### Next steps

* [manage-appsec-initiatives](appsec-initiatives/manage-appsec-initiatives "mention")
* [stop-an-initiatives-risk-from-returning](appsec-initiatives/stop-an-initiatives-risk-from-returning "mention")

### Links

* Supply Chain attack initiatives: To track every issue of one supply chain attack, create the initiative from the attack. See [create-and-track-a-remediation-initiative](../../software-supply-chain-security/supply-chain-attacks/create-and-track-a-remediation-initiative "mention")
* For how cases and initiatives work across Cortex Cloud, see [Cases and issues](https://app.gitbook.com/s/mxWuY3s7AUvWfzCV9p1A/cases-and-issues "mention").
