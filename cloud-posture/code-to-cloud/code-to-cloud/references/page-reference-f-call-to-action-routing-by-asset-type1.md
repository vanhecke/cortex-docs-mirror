---
description: Review call-to-action routing for Code-to-Cloud assets by asset type.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Reference F: Call-to-action routing by asset type

This appendix lists the Code-to-Cloud tab's empty-state and partial-state call-to-action routing by asset type and trace condition.

| Asset type / condition              | Call-to-action routes to | Use when                                                                                           |
| ----------------------------------- | ------------------------ | -------------------------------------------------------------------------------------------------- |
| Repository or Software Package      | Onboard Pipeline         | The build/deploy pipeline is not yet onboarded, breaking the Build/Deploy trace.                   |
| General cloud asset                 | Onboard                  | The cloud asset lacks the upstream data source needed to trace it back to code.                    |
| IaC Resource with YOR tag           | Onboard                  | The IaC resource carries a YOR tag but the runtime cloud side is not yet onboarded.                |
| IaC Resource without YOR tag        | Enable Tagging Bot       | No YOR tag exists, so the tagging bot must be enabled to write the trace tag.                      |
| Partial trace (any supported asset) | Add Data Source          | Some phases are connected and at least one data source is missing to complete the remaining phase. |
