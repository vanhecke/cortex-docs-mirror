---
description: Copy Prisma Cloud CSPM configurations into Cortex Cloud using Upgrade Helper.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Copy CSPM configurations

### Rules

When you copy **Rules** in the Upgrade Helper, the following actions occur:

* Prisma Cloud Custom Policies (Config, Attack Path, and Data) are copied as Detection Rules in Cortex Cloud.
* The enabled/disabled state of the default policies is also applied to the corresponding Detection Rules in Cortex Cloud.

#### Verify copied rules

After you follow the steps listed in **Copy configurations**, navigate to **Posture Management** → **Rules & Policies** → **Rules** → **Cloud Security** to view the list of rules that were copied.

### Custom policies

When you copy **Custom Policies** in the Upgrade Helper, the Prisma Cloud Custom Alert Rules are copied as Policies in Cortex Cloud.

#### Verify copied policies

After you follow the steps listed in **Copy configurations**, navigate to **Posture Management** → **Rules & Policies** → **Policies** → **Cloud Security** to view the list of policies that were copied.

When verifying the list of policies, note the following details:

* The policy name will have a **prisma\_cloud\_copy** suffix.
* To verify that the **prisma\_cloud\_alert\_rule** label was added to your policies, click the three dots next to **Create Policy** and select **Labels** from under **Add Columns**.
* Click on a policy to view its details and review the issues that were generated.

| Alert Rule name in Prisma Cloud                    | Result after copying to Cortex Cloud                                                               |
| -------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| Alert rule default config or attack                | Policies are created                                                                               |
| Alert rule custom config or attack path            |                                                                                                    |
| Alert rule with custom compliance standard filter  |                                                                                                    |
| Alert rule with Email and Slack notification setup |                                                                                                    |
| Alert rule without Email notification setup        |                                                                                                    |
| Alert rule with CIEM policies                      | <p>Policies are not created:</p><ul><li>IAM policy</li><li>Attack path with CIEM finding</li></ul> |
| Alert rule with network or audit event policies    | <p>Policies are not created:</p><ul><li>Network</li><li>Audit event</li><li>Anomaly</li></ul>      |

### Automation rules

When you copy **Automation Rules** in the Upgrade Helper, the Prisma Cloud Notifications are copied as Automation Rules in Cortex Cloud.

You can copy Prisma Cloud notifications that were configured for:

* Alert rules with default Config or Attack Path policies
* Alert rules with Slack and Email notification setup

#### Verify copied notifications

After you follow the steps listed in **Copy configurations**, navigate to **Investigation & Response** → **Automation** → **Automation Rules** to view the list of notifications that were copied.

The notification type is Email and has a **prisma\_cloud\_copy** suffix. You can view the corresponding Policy ID and the email recipient.

| Alert rule in Prisma Cloud                             | Notification channels configured for alert rule in Prisma Cloud | Result after copying to Cortex Cloud  |
| ------------------------------------------------------ | --------------------------------------------------------------- | ------------------------------------- |
| Alert rule with default Config or Attack Path policies | Email                                                           | Automation rule is created with Email |
| Alert rule with Slack and Email                        | Slack and Email                                                 |                                       |
| Alert rule with no Email                               | Slack                                                           | Automation rule is not created        |
| Alert rule with custom Config or Attack Path policies  | Not applicable                                                  |                                       |

### Custom compliance standards

When you copy **Custom Compliance Standards** in the Upgrade Helper, the Prisma Cloud Custom Compliance Standards are copied to Cortex Cloud.

#### Verify copied compliance standards

After you follow the steps listed in **Copy configurations**, navigate to **Posture Management** → **Compliance** → **Standards** to view the list of custom compliance standards that were copied.
