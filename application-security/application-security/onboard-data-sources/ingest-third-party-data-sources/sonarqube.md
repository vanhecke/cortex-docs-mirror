---
description: Ingest SonarQube SAST findings into the Code Weaknesses table.
tags:
  - cortex-cloud
  - appsec
---

# SonarQube

Ingest SAST findings directly from SonarQube into Cortex Cloud Application Security. This allows you to use Cortex Cloud Application Security's analysis and visualization tools to identify critical vulnerabilities, prioritize remediation efforts, and improve your application code security. The findings enter the Code Weaknesses table with the same Urgency-based prioritization applied to every other scanner, eliminating the need to triage vulnerabilities in a separate vendor console.

## Limitation

SonarQube multi-quality rules are not supported.

## Select your onboarding path

SonarQube has three deployment shapes, and Cortex Cloud reaches each one differently. Select the onboarding path that matches your SonarQube deployment before you begin, because the connection inputs and the network path differ.

| Onboarding path                        | Use when                                                                            | Network path                                    |
| -------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------- |
| **SonarCloud (SaaS)**                  | You use the cloud-hosted `https://sonarcloud.io` service                            | Direct internet path                            |
| **SonarQube Server — Direct**          | You run a self-hosted SonarQube Server that is publicly reachable from Cortex Cloud | Direct internet path                            |
| **SonarQube Server — via Transporter** | You run an on-premises SonarQube Server that is not reachable from the internet     | Routed through the Broker VM AppSec Transporter |

## When to Use a Transporter

If your self-hosted integration is not publicly accessible, you must use the Broker VM AppSec Transporter to bridge the connection. A direct connection to a private domain fails because Cortex Cloud cannot reach the on-premises host.

Whether you need a Transporter depends on your domain type:

* **Private domains**: Always use a Transporter. Make sure the Transporter has an AppSec applet enabled so it appears in the onboarding wizard
* **Public domains**: No Transporter is needed. You will use an egress rule instead

For more information on Transporter, refer to [transporter-over-broker-vm](../transporter-over-broker-vm "mention").

## Prerequisites <a href="#prerequisites" id="prerequisites"></a>

Verify the following before you begin. **Common prerequisites** apply to every onboarding path, and must be completed by all users, regardless of the chosen onboarding path. **Path-specific prerequisites are** additional requirements that apply only to a specific onboarding path.

### Common prerequisites

| Prerequisite                   | Description                                                                                                    |
| ------------------------------ | -------------------------------------------------------------------------------------------------------------- |
| **Cortex Cloud license**       | An active Cortex Cloud license with Application Security add-on entitlements                                   |
| **RBAC roles and permissions** | **View/Edit** permissions for **Data Sources & Integrations** **RBAC**: AppSec Admin or Instance Administrator |
| **SonarQube URL**              | The SonarQube or SonarCloud base URL. The URL must start with `https://`                                       |

**Why administrator permissions are required**

Cortex Cloud only reads data from SonarQube Server and SonarCloud (projects, branches, issues, and rules) and never modifies your settings or code. Administrator-level token permissions (**Administer** on the organization for SonarCloud, or **Administer System** for SonarQube Server) are required because Sonar restricts the `/api/projects/search` endpoint, which Cortex Cloud uses for connection validation and project discovery, to administrators. Read-only tokens are not supported.

### Dedicated SonarCloud (SaaS) prerequisites

| Prerequisite                  | Description                                                                                                                                                                                                                             |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **SonarQube Cloud API token** | A personal access token of a user with the **Administer** permission on the organization, or a Scoped Organization Token (`sqco_…`) granted that permission                                                                             |
| **Organization key**          | The unique organization identifier parsed from your SonarCloud URL. For example, in `https://sonarcloud.io/organizations/acme-corp`, the key is `acme-corp`. Cortex Cloud rejects a SonarCloud integration that has no organization key |

### Common SonarQube Server prerequisites - Direct and via Transporter

| Prerequisite                   | Description                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **SonarQube Server API token** | A user token (starts with `squ_`; paste the full value, including the prefix) of a user with the **Administer System** global permission. Note: Analysis tokens (`sqa_`, `sqp_`) are not supported. Generate the token in SonarQube from **User** > **My Account** > **Security**. For more information, refer to the [SonarQube documentation](https://docs.sonarsource.com/sonarqube-server/latest/user-guide/managing-tokens/#generating-a-token). |
| **Egress path**                | Create an egress path to establish the designated route for outbound data transmission from Cortex Cloud to third-party services. For more information about configuring egress paths, refer to [Egress configurations](https://docs-cortex.paloaltonetworks.com/access?ft:baseId=UUID-92a164f9-0193-4a89-1194-4807bab04bc2).                                                                                                                         |

### Dedicated prerequisites for integration via Transporter

Require the following prerequisites when integrating through Transporter, In addition to the Common SonarQube Server prerequisites above.

| Prerequisite                   | Description                                                                                                                                                                                                                        |
| ------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Broker VM**                  | A deployed Broker VM that can reach the on-premises SonarQube Server over the internal network                                                                                                                                     |
| **AppSec Transporter applet**  | <p>The <code>APP_SEC_TRANSPORTER</code> applet activated on the Broker VM, with at least one enabled connection.</p><p>NOTE: If this connection is missing or disabled, the integration will enter an invalid connection state</p> |
| **Reachable SonarQube Server** | An on-premises SonarQube Server reachable from the Broker VM over `https://`                                                                                                                                                       |

**NOTE**: For information on the Transporter over Broker VM solution, including setup, refer to [transporter-over-broker-vm](../transporter-over-broker-vm "mention").

## Manage integration instances

Manage administration channels, credential rotation, and integration deletion in [third-party-integrations-lifecycle-administration-and-automation](third-party-integrations-lifecycle-administration-and-automation "mention").

## Manage ingested findings

Investigate findings, prioritize issues, remediate risks, and enforce policies in [manage-the-third-party-data-lifecycle](../../../application-security-posture-management-aspm/manage-the-third-party-data-lifecycle "mention").

## Next step

* [onboard-via-tenant-ui](sonarqube/onboard-via-tenant-ui "mention")
