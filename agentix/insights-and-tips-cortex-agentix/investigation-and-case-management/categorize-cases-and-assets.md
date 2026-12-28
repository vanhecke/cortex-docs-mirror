---
description: >-
  Learn how Cortex AgentiX categorizes cases, issues, assets, and indicators
  using domains, fields, groups, and tags.
tags:
  - cortex-agentix
---

# Categorize cases and assets

Cortex AgentiX gives you several ways to categorize work. Each has a different purpose.

| Mechanism                  | Use it to                                                                   | Notes                                                                                                |
| -------------------------- | --------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| **Case and issue domains** | Separate response areas, such as Security, Posture, Health, Hunting, and IT | Every case and issue has one domain. You can create custom domains for workflows such as compliance. |
| **Custom case fields**     | Add business classifications, such as business unit, impact, or use case    | Add fields to layouts and to the cases table, and filter and report on them                          |
| **Indicator tags**         | Label threat intelligence indicators                                        | Appended across sources                                                                              |

### Domains

Issues get a domain automatically, and their case inherits it. Use built-in domains where possible. Custom domains may not work with all content, and smart grouping and SmartScore aren't supported for them. A domain can't be changed after it's assigned. See [Case and issue domains](../../detect-investigate-and-respond-to-threats/investigation-and-response/overview-of-cases/case-and-issue-domains) and [Create a case domain](../../configure-cortex-agentix/cases-and-issues-configuration/customize-your-cases/create-a-case-domain).

### Custom fields

See [Create custom case fields](../../configure-cortex-agentix/cases-and-issues-configuration/customize-case-fields-and-layouts/case-fields/create-custom-case-fields).
