---
description: >-
  Pairing access control in Cortex XSIAM allows child tenant administrators to
  manage and restrict a paired parent tenant's permissions and data scope.
tags:
  - cortex-xsiam
---

# Pairing accesss control

Pairing access control is a security model for MSSP/MT tenant pairing that gives child tenants control over the access a paired parent tenant has into their environment. When a main tenant pairs with a child tenant, Cortex XSIAM automatically generates an API key on the child tenant that represents that pairing. With pairing access control enabled, this pairing API key is assigned a dedicated system role, **Pairing Key**.

Administrators at the child tenant, the managed organization, can view this pairing key in **Settings > Configuration > API Keys**, and can change its role and access scope, without affecting the underlying pairing itself.

{% hint style="info" %}
**NOTE**

Pairing access control is not enabled by default. Contact Customer Support to enable this feature for your tenant.
{% endhint %}

### Benefits of pairing access control

Pairing access control gives child tenant administrators direct control over what a paired parent tenant can access, through the pairing API key that represents that connection:

* **Curated set of permissions**: New pairing keys are assigned the **Pairing Key** role, which grants the operations typically needed for parent-to-child activity.
* **Control over permissions and data scope**: Child tenant administrators can edit the **Pairing Key** role's permissions, and edit the pairing key’s API settings directly to narrow which data the pairing key can access to match their own requirements. When the pairing key is first created, its data access scope starts out unrestricted; the child tenant administrator can then narrow that data scope afterward, independently of the role's permissions.

### Comparison

| **Aspect**                                | **Pairing access control not enabled (default)** | **Pairing access control enabled**                                                                    |
| ----------------------------------------- | ------------------------------------------------ | ----------------------------------------------------------------------------------------------------- |
| Role assigned                             | Administrator                                    | Pairing Key                                                                                           |
| Permission grant                          | Full administrator permissions                   | A curated set of permissions covering the operations typically needed for parent-to-child activity.   |
| Visibility in API Keys table              | Hidden from the standard API Keys view           | Visible in **Settings > Configuration > API Keys.**                                                   |
| Initial data access scope                 | Not scope-restricted                             | Unrestricted (Scope-Based Access Control (SBAC) full access), narrowed by the child tenant as needed. |
| Role permissions editable by child tenant | No                                               | Yes                                                                                                   |
