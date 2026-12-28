---
description: >-
  Accepted values, defaults, and limits for each field in the Add a New
  Application dialog.
tags:
  - cortex-cloud
  - appsec
---

# Reference: Business application fields

This reference lists every field in the **Add a New Application** dialog. For each field it gives the accepted values, the default, and the limits. Use it when you create a business application manually, or to check the values a field accepts before you edit an application.

**Scope:** This page covers the fields and their limits. It does not cover how membership criteria select assets, or how to import applications from a file. For importing, see [import-applications-from-a-csv-file](../import-applications-from-a-csv-file "mention").

### How the dialog is organized

The **Add a New Application** dialog shows five fields by default: **Application Name**, **Category**, **Description**, **Business Criticality**, and **Business Unit**. Select **Advanced** to show the operational context, owner, routing, and custom property fields.

Three fields are required: **Application Name**, **Category**, and **Business Criticality**. **Create** stays unavailable until every required field has a value. If **Application Name** is empty, the dialog shows **Application name is required**.

Each tenant can hold up to 5,000 business applications by default. You can't create an application when the tenant is at its limit.

### General fields

| Field                    | Required | Default              | Accepts                     | Limits                                                                                                                                                                |
| ------------------------ | :------: | -------------------- | --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Application Name**     |     ✓    | Empty                | Free text                   | Must be unique in the tenant. If the name is already in use, the dialog shows **Application name already exists**. Can't be changed after the application is created. |
| **Category**             |     ✓    | Business Application | Business Application        | Can't be changed after the application is created.                                                                                                                    |
| **Description**          |     ✗    | Empty                | Free text                   | —                                                                                                                                                                     |
| **Business Criticality** |     ✓    | Medium               | Critical, High, Medium, Low | One value. Business criticality feeds issue prioritization and Urgency.                                                                                               |
| **Business Unit**        |     ✗    | Empty                | One free-text value         | One business unit per application.                                                                                                                                    |

{% hint style="warning" %}
**Business Unit values must match exactly.** Cortex Cloud compares business unit values exactly, including capitalization and spacing. `Payments`, `payments`, and `Payments Team` are three separate business units in the Business Unit widget, in inventory filters, and in policy scope. Before you type a business unit, check the existing values in the **Business Unit** widget of the Business Applications inventory, and reuse the existing value character for character. To change the business unit on several applications at once, use **Edit business unit** in Business application assets.
{% endhint %}

### Advanced: operational context

| Field                    | Required | Default | Accepts                                         | Limits                                                 |
| ------------------------ | :------: | ------- | ----------------------------------------------- | ------------------------------------------------------ |
| **Status**               |     ✗    | Active  | Active, In Development, Demo, Dormant, Sunset   | One value.                                             |
| **Type**                 |     ✗    | SaaS    | SaaS, Mobile, AI, Desktop, Other                | An application can have more than one type.            |
| **Deployment type**      |     ✗    | N/A     | IaaS, K8s, PaaS, Hybrid, On premises, N/A       | An application can have more than one deployment type. |
| **Data classification**  |     ✗    | Unknown | Highly sensitive, Confidential, Public, Unknown | One value.                                             |
| **Application exposure** |     ✗    | Unknown | External, Internal, Unknown                     | One value.                                             |

Use these values to pick the right option:

* **Status:** Select **In Development** for an application with no production environment yet, **Dormant** for an application that is temporarily down, and **Sunset** for an application being phased out. Select **Demo** for demonstration applications.
* **Type:** Select **Other** only when no other type applies.
* **Data classification** and **Application exposure:** Set these if you know them. Cortex Cloud can also set them from the application's assets. Data classification can come from a data classification profile on an asset in the application. Exposure becomes **External** when any asset in the application is externally reachable.

### Advanced: owners

The **Owners** group holds four owner fields. Every owner field is optional.

| Field                 | Accepts                        | Limits            |
| --------------------- | ------------------------------ | ----------------- |
| **Business**          | Email addresses or group names | Multiple entries. |
| **VP Eng**            | Email addresses or group names | Multiple entries. |
| **Security champion** | Email addresses or group names | Multiple entries. |
| **DevOps/IT**         | Email addresses or group names | Multiple entries. |

Cortex Cloud doesn't check that an owner entry is a valid email address, or that the person or group exists. Check the spelling before you save.

### Advanced: routing links

| Field                 | Required | Default | Accepts                                                                                                   | Limits                                         |
| --------------------- | :------: | ------- | --------------------------------------------------------------------------------------------------------- | ---------------------------------------------- |
| **Notification link** |     ✗    | Empty   | The URL of the channel where owners receive notifications, for example a Slack or Microsoft Teams channel | One link per application. Must be a valid URL. |
| **Ticketing link**    |     ✗    | Empty   | The URL of the ticketing destination for the application, for example a Jira project                      | One link per application. Must be a valid URL. |

Enter the full URL, including the scheme, for example `https://example.com`. Only `http://` and `https://` URLs are accepted. If the value isn't a valid URL, the dialog shows **Enter a valid URL (e.g. https://example.com)** under the field.

Each application holds one notification link and one ticketing link, shared by all four owner groups. To route work differently for each owner group, use separate channels outside these fields.

In the application side card, the notification link appears as a **Notification** link that opens the channel in a new tab.

### Advanced: custom properties

Use **Custom properties** to record organization-specific attributes that have no dedicated field, such as data center location, cost center, or exposed APIs.

| Element   | Accepts   | Limits          |
| --------- | --------- | --------------- |
| **Key**   | Free text | Can't be empty. |
| **Value** | Free text | Can't be empty. |

Enter a key and a value, then select **Add**. Repeat for each property.

* **Number of properties:** Up to seven per application. When an application has seven, **Add** is unavailable and its tooltip shows **Maximum of 7 custom properties reached**.
* **Duplicate keys:** If you add a key that already exists, its value is replaced.
* **Where custom properties appear:**
  * **Unified Asset Inventory table:** Each property is available as a table column, and you can sort and filter the table by it.
  * **Application side card:** The side card shows the application's custom properties.
* **Where you can't use them:** Asset groups, policy scope, and access scoping `[UNCONFIRMED]`. To scope a policy by an application attribute, use **Business Unit** instead.

### Fields you can't change later

**Application Name** and **Category** are fixed when you create the application. You can edit every other field in this reference at any time. In the **Edit Application Details** dialog, **Application Name** and **Category** are shown but can't be edited.
