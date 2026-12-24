---
description: >-
  Manage access to Cloud Identity Security trusted domains and trusted users in
  Cortex XSIAM.
tags:
  - cortex-xsiam
---

# Trusted Entities permissions

Controls access to trusted entities: the external domains and users that Cortex XSIAM treats as trusted. When Cortex XSIAM discovers an external identity, it checks the identity against these lists and marks it as **Trusted** or **Untrusted**, so that only untrusted sharing and access are highlighted.

Users manage trusted entities by going to **Settings** → **Configurations** → **Identity Configuration** → **Trusted Entities**. The page has two lists, **Allowed Domains** and **Allowed Users**.

{% hint style="info" %}
**Applies to:** Cloud Identity Security only. Requires a Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium license.
{% endhint %}

For more information, see [Configure Cloud Identity Security](../../../cloud-security/cortex-cloud-identity-security/configure-cortex-cloud-identity-security).

| Permission | Description                                                                                                                                                   | Roles Example                                                                                                                                                                                                                                   |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| None       | No access to trusted entities. The **Trusted Entities** page is hidden.                                                                                       | Users who don't work with Cloud Identity Security.                                                                                                                                                                                              |
| View       | Read-only access to the **Allowed Domains** and **Allowed Users** lists. Users can't add, edit, or delete entries.                                            | <ul><li>SOC Tier-1, 2, and 3 Analysts: Check whether an external identity is trusted during triage and investigation.</li><li>Threat Hunter: Understand which external domains and users are excluded from untrusted access findings.</li></ul> |
| View/Edit  | All View capabilities, plus adding, editing, and deleting trusted domains and trusted users. You can add up to 1,000 trusted domains and 1,000 trusted users. | Security Engineer: Maintain the trusted domains and trusted users lists.                                                                                                                                                                        |

**Predefined user roles**

* **Identity Security Administrator:** View/Edit.
* **Identity Security Viewer:** View.

{% hint style="info" %}
The ITDR built-in roles (Identity Security Runtime Administrator and Identity Security Runtime Viewer) don't include this permission.
{% endhint %}

#### Required and recommended permissions

Trusted entities affect how Cloud Identity Security classifies identities and access. Consider adding these permissions:

| Permission        | Permission Level | Reason                                                                                         |
| ----------------- | ---------------- | ---------------------------------------------------------------------------------------------- |
| Identity Security | View             | Recommended. Lets users see the external identities and access that trusted entities apply to. |
| Cases & Issues    | View             | Recommended. Lets users review the identity issues raised for untrusted external access.       |
| Audit             | View             | Recommended to track changes to the trusted entities lists.                                    |
