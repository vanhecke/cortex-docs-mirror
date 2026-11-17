---
description: >-
  Configure identity profiles for endpoint-related identity protection settings
  in Cortex XSIAM.
tags:
  - cortex-xsiam
---

# Set up Identity profiles

{% hint style="success" %}
**Prerequisites**

* Requires the ITDR add-on.
* Available only as a Windows profile.
{% endhint %}

The Identity Profile centralizes identity security policies for Domain Controllers. It supports consistent security controls across your environment. After configuration, this profile must be mapped to policies for Domain Controller endpoints.

{% hint style="info" %}
### Note

Identity Profile is supported by Cortex XSIAM 3.6, Cortex XDR 3.5, Cortex XDR 5.1, or Cortex Cloud Runtime 2.1 or later. It also requires Cortex XDR agent 9.1 or later. It is unavailable for Cortex XDR 2.x and Cortex XDR 3.x tenants.

Conditional Access Policy (CAP) requires agent version 9.3 or later, and takes effect after agent restart.

Active Directory Security Posture Management (AD-SPM) requires agent version 9.3 or later.

Policies can contain an Identity Profile in mixed-agent environments. Agents earlier than version 9.1 ignore these settings.

Identity Profile is available in Windows endpoints.
{% endhint %}

To customize settings for specific agents, create an Identity Profile and assign it to policy rules for Domain Controller endpoints.

1. Add a profile and define its basic settings.
   1.  Go to **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Profiles**. Select **+ Add Profile**, then select whether to create or import a profile.

       <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p>Imported profiles are added. They do not replace existing profiles.</p></div>
   2. Select the **Windows** platform and **Identity** profile type.
   3. Click **Next**.
   4. Enter a unique **Profile Name**. Use only letters, numbers, or spaces. Names must contain 30 characters or fewer.
   5. Add a **Description** with the profile's purpose or business reason. For example, include a case ID or help desk ticket link.
2.  Use the toggle to enable or disable **AD-SPM**.\
    Use **Active Directory Security Posture Management** to monitor Active Directory for risky account configurations, weak or compromised passwords, unused accounts, and excessive privileges.

    When enabled, both **Weak Password** and **AD-SPM** are enabled.
3.  Use the toggle to enable or disable **Conditional Access**. When enabled, configure these options:

    | Item                           | Options                       | More details                                                                                                                                                                                                                           |
    | ------------------------------ | ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
    | Silent Logging Mode            | `On` `Off`                    | When set to **On**, you can observe the impact of this profile before enforcing policies.                                                                                                                                              |
    | Service Availability Fail-Mode | `Allow Access` `Block Access` | Defines global system behavior when the entire Conditional Access service is unavailable and rule evaluation is impossible. **Allow Access** minimizes disruption and helps prevent user lockout. **Block Access** maximizes security. |
    | Conditional Access Policy      | —                             | Open the **Identity Access Rules** page to view or change current Conditional Access policies.                                                                                                                                         |
4.  Configure **LDAP Protection** to analyze and act on suspicious LDAP queries sent to Domain Controllers. This feature detects and blocks Active Directory reconnaissance attacks. Use the toggle to enable or disable it.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p>LDAP Protection takes effect after an agent restart.</p></div>

    | Item                                              | Options                 | More details                                                                                                     |
    | ------------------------------------------------- | ----------------------- | ---------------------------------------------------------------------------------------------------------------- |
    | Action Mode                                       | Block, Report, Disabled | The Cortex XDR agent performs this action when it detects suspicious Domain Controller queries.                  |
    | Monitor and Collect Domain Controller LDAP Events | Enabled, Disabled       | When enabled, the agent collects LDAP query information and creates events for investigating suspicious queries. |
5. Click **Create** to save the profile.

### What to do next

Apply the new profile by adding it to a policy rule. You can also define other profiles first. Policy rules let you select the endpoints that receive the policy.

<details>

<summary>Create a policy rule from the Prevention Profiles page</summary>

1. Go to **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Profiles**.
2. Right-click the new profile and select **Create a new policy rule using this profile**.
3. Configure the policy rule.

</details>

<details>

<summary>Edit an existing policy rule from the Policy Rules page</summary>

1. Go to **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Policy Rules**.
2. Right-click an existing policy and select **Edit**.
3. Add the new profile to the policy rule.

</details>

<details>

<summary>Create a new policy rule from the Policy Rules page</summary>

1. Go to **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Policy Rules**.
2. Click **Add Policy**.
3. Configure a policy that includes the new profile.

</details>
