---
description: Connect Bitbucket Data Center to Cortex Cloud Application Security.
tags:
  - cortex-cloud
  - appsec
---

# Onboard Bitbucket Data Center

## Onboard Bitbucket Data Center

{% hint style="warning" %}
### Prerequisites

Before you begin:

* **Cortex Cloud user permissions**: Ensure you have **View/Edit** permissions for **Data Sources and Integrations**. Use the AppSec Admin or Instance Administrator role.
* **Bitbucket authorization (PAT)**: Complete [Reference A: Create a Bitbucket Data Center PAT](reference-a-create-a-bitbucket-data-center-pat). OAuth is not supported.
  * **Scopes and permissions**: The PAT requires **Administrator** permissions for both **Projects** and **Repositories**.
  * **Expiration and rotation**: Configure automatic expiration. Complete [Reference B: Rotate Bitbucket Data Center tokens](reference-b-rotate-bitbucket-data-center-tokens) before the PAT expires.
* **Onboarding port**: Allow port `443` for outbound HTTPS communication to Cortex Cloud. A Transporter uses port `443` for its WSS tunnel.
* **Egress path**: Create an egress path for outbound data transmission from Cortex Cloud to third-party services. For details, refer to [Egress configurations](https://app.gitbook.com/s/SqEFcjERpi4JSgB9LjVw/egress-configurations "mention")
{% endhint %}

### Onboarding steps

1. Navigate to **Settings** → **Data Sources & Integrations** → **+ Add New**.
2. Search for **Bitbucket Data Center**. Select **Add** or **Add Another Instance**.
3. Enter your domain on **Configure Domain**. Select **Next**.
4.  Optional: Select your Broker VM and Transporter applet.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p>For setup details, refer to <a href="../../transporter-over-broker-vm">Transporter over Broker VM</a>.</p></div>
5. Select **Next**.
6. On **Create a Personal Access Token**, paste your PAT. Select **Next**.
7. On **Select Repositories**, choose the repositories to connect:
   * Permit all existing repositories.
   * Permit all existing and future repositories.
   * Select **Choose from repository list** and choose repositories.
8. Select **Save**, then select **Close**.

{% hint style="info" %}
Confirm that the wizard shows **Instance Successfully Created**.
{% endhint %}

### Verify integration

1. On **Data Sources & Integrations**, search for **Bitbucket Data Center**.
2. Select the result.
3. Confirm that your instance status is **Connected**.

### Next steps

View repository assets and mitigate detected issues.

For subscribed webhook events, refer to [Reference C: Bitbucket Data Center events](reference-c-bitbucket-data-center-events).

### Manage the integration

#### Instance-level actions

1. Navigate to **Settings** → **Data Sources & Integrations** and search for **Bitbucket Data Center**.
2. Select the matching result.
3. Locate your instance from the displayed list, right-click it, then select an option:
   * **Edit instance**: Opens the onboarding wizard, where you can change the instance configuration.
   * **Delete instance**: Deletes the instance and previous scan data.
   * **Copy entire row**: Copies all row values to the clipboard.

#### Repository-level actions

Right-click a connected repository to **Set Scanned Branches**, run a manual scan through **Scan Repository**, modify the **Scan Configuration**, or **Remove Repository** entirely. You can toggle specific scanners and manage PR behavior in **Scan Configuration**.

1. Locate your instance. See [Verify integration](#verify-integration) above.
2. Select the instance. A list of connected repositories appears.
3. Right-click a repository, select the required action, then click **Save**.
