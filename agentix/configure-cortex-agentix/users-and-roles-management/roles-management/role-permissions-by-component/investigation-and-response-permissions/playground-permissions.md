---
description: >-
  Configure Cortex AgentiX Playground permissions for testing automation
  commands, scripts, playbooks, and integrations.
tags:
  - cortex-agentix
---

# Playground permissions

Controls Playground **Investigation & Response** → **Automation** → **Playground**, which is a testing environment for commands and scripts that is not connected to a live (active) investigation. For more information, see [Use the War Room in an investigation](../../../../../detect-investigate-and-respond-to-threats/investigation-and-response/investigate-issues/use-the-war-room-in-an-investigation).

| Permission | Description                                                                                      | Roles Example                                                                                                                |
| ---------- | ------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| None       | Users cannot access the **Playground** page and cannot test commands, scripts, and integrations. | SOC Tier-1 analysts: Do not need Playground access for basic triage.                                                         |
| View/Edit  | Users can access the **Playground** page and can test commands, scripts, and integrations.       | SOC Tier 2 and 3 Analysts, Security Engineers, and Security Admins: Benefit from playground access for testing and learning. |

**Required and recommended permissions**

Consider adding the following permissions:

| Permission     | Permission Level | Reason                                                     |
| -------------- | ---------------- | ---------------------------------------------------------- |
| Scripts        | Enabled          | Strongly recommended to see the scripts being tested.      |
| Playbooks      | Enabled          | Strongly recommended to test playbook commands in context. |
| Cases & Issues | View             | Recommended, as commands reference case data.              |
| Query Center   | View             | Recommended for XQL query testing.                         |
