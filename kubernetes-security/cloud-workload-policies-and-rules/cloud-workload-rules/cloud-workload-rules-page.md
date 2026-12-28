---
description: Manage default and custom cloud workload rules.
tags:
  - cortex-cloud
  - kspm
---

# Cloud workload rules page

The **Cloud Workload Rules** page allows users to manage rules. Users can create, edit, filter, and manage rules.

{% hint style="info" %}
#### Note

Keep the following caveats in my mind when working with Rules:

* Instance Administrators are able to view all facets of Rules without restrictions, even if Scope Based Access Control (SBAC) roles are in effect. Learn more about [SBAC](file:///document/preview/1410276#UUID-c3eebdf1-af6e-6820-c11d-457e6aabae48).Manage user scope
* If you’ve been assigned a custom role with View/Edit permissions limited by SBAC, you may not be able to view specific Rules.
* You can further narrow your search in a Rules table by using SBAC to limit the scope of the finding, issues, and case counts.
{% endhint %}

The Widget section enables the users to get 'at-a-glance' based on Platform, Rule type and Scanner type.

The Cloud Workload Rules page displays both the default rules and user-configured rules, with the following fields.

**Rule table columns**

| Column Name           | Description                                                                                                                                                              |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Rule ID**           | A unique identifier assigned to each rule.                                                                                                                               |
| **Rule Name**         | The name of the rule, typically defined by the user or system.                                                                                                           |
| **Description**       | A brief summary of the rule's purpose and functionality.                                                                                                                 |
| **Policies**          | Lists the policies in which the rule is included.                                                                                                                        |
| **Controls**          | Compliance controls associated with the rule for regulatory adherence.                                                                                                   |
| **Platform**          | Specifies the platform or environment the rule applies to. For example: **Linux, Windows**or **Kubernetes**.                                                             |
| **Scanner**           | The tool or method used to evaluate findings, such as _Inventory Scanner_, _Agentless Disk Scan, Host Scanner, Kubernetes Connector or Kubernetes File System Scanner_ . |
| Severity              | Defines the severity of the rule.                                                                                                                                        |
| **Data Type**         | The type of data the rule evaluates. For example: **Hosts** or **Kubernetes Resources**                                                                                  |
| **Created By**        | The user who created the rule.                                                                                                                                           |
| **Last Modified**     | The date and time the rule was last updated.                                                                                                                             |
| **Rule Type**         | Indicates whether the rule is a **Built-in** or Custom rule.                                                                                                             |
| Remediation           | Defines the remediation steps to address the detected misconfiguration.                                                                                                  |
| **Applicable assets** | Supported applicable asset types.                                                                                                                                        |
| **Available actions** | Indicates whether the available action is **Prevent and Create an Issue** or **Create an Issue**                                                                         |
| **Standards**         | Associated compliance standards or controls                                                                                                                              |
| **Open issue**        | No. of open issue related to this rule.                                                                                                                                  |
