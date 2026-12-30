# Onboard GitHub Enterprise (On-Prem)

Path: Cortex Cloud Application Security > Application Security > Onboard data sources > Onboard version control systems > GitHub Enterprise (On-Prem) > Onboard GitHub Enterprise (On-Prem)
Source: https://cortex-docs.paloaltonetworks.com/application-security/application-security/onboard-data-sources/onboard-version-control-systems/github-enterprise-on-prem/onboard-github-enterprise-on-prem
Products: cortex-cloud, appsec
Summary: Connect GitHub Enterprise Server repositories to Cortex Cloud.
## Prerequisites

#### Cortex Cloud requirements

* **User permissions**: You need **View/Edit** permissions for **Data Sources and Integrations**. Use the AppSec Admin or Instance Administrator role
* **Onboarding port**: Allow port `443` for outbound HTTPS communication to Cortex Cloud. A Transporter uses port `443` for its WSS tunnel
* **Egress path**: Create an egress path for outbound data transmission from Cortex Cloud. Refer to Egress configurations
* **Allow list**: Add the applicable [Reference B: Egress proxy IP addresses](reference-b-egress-proxy-ip-addresses.md) to your allow list

#### GitHub Enterprise requirements

* **Organization permissions**: You need **Organization Owner** permissions to install the Cortex application. Repository administrators require explicit organization approval to install GitHub Apps.
* **OAuth scopes**: Review [Reference A: GitHub Enterprise OAuth scopes](reference-a-github-enterprise-oauth-scopes.md).

## Onboarding steps

1. In Cortex Cloud, navigate to **Settings** → **Data Sources & Integrations** → **+ Add New**.
2. Search for **GitHub Self Managed (On-Prem)** → Select **Add** or **Add Another Instance**.
3. Enter your domain in **Configure Domain**.
4.  Optional: Select your Broker VM and Transporter applet.

    > **Note:**
> For setup details, refer to [Transporter over Broker VM](../../transporter-over-broker-vm.md).

5. Select **Register**. Copy the **Application Name**, **Homepage URL**, and **Authorization Callback URL**.
6. In GitHub Enterprise, register a new OAuth application with those values. Copy its **Client ID** and **Client Secret**.
7. In Cortex Cloud, paste the client credentials and select **Authorize**.
8. Select the repositories to connect, then select **Next**.
9. (Optional) On the **Advanced Security** step, turn on **Enable GitHub Advanced Security ingestion** to ingest open Dependabot (SCA) and code scanning (SAST) alerts from GitHub Enterprise Server. Choose the scan types and the repositories. For details, refer to Reference D: GitHub Advanced Security ingestion. To skip GHAS ingestion, leave the toggle off.
10. Select **Finish** to create the integration, then select **Close**.

## Verify integration

1. On **Data Sources & Integrations**, search for **GitHub Self Managed (On-Prem)**.
2. Select the instance and confirm its status is **Connected**.

## Next steps

View repository assets and mitigate detected issues.

## Manage the integration

#### Instance-level actions

1. Navigate to **Settings** → **Data Sources & Integrations** and search for **GitHub Self Managed (On-Prem)**.
2. Select the matching result.
3. Locate your instance from the displayed list, right-click it, then select an option:
   * **Edit instance**: Opens the onboarding wizard, where you can change the instance configuration, including GitHub Advanced Security ingestion on the **Advanced Security** step. Turning off GHAS ingestion, clearing a scan type, or narrowing the repositories it applies to deletes the GHAS findings already ingested. For details, refer to reference-d-github-advanced-security-ingestion
   * **Delete instance**: Deletes the instance and previous scan data.
   * **Copy entire row**: Copies all row values to the clipboard.

#### Repository-level actions

Right-click a connected repository to **Set Scanned Branches**, run a manual scan through **Scan Repository**, modify the **Scan Configuration**, or **Remove Repository** entirely. You can toggle specific scanners and manage PR behavior in **Scan Configuration**.

1. Locate your instance. See [Verify integration](#verify-integration) above.
2. Select the instance. A list of connected repositories appears.
3. Right-click a repository, select the required action, then click **Save**.
