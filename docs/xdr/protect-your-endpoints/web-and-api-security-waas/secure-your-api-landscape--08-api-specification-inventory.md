# Secure your API landscape

Path: Cortex XDR Documentation > Protect your endpoints > Web and API Security (WAAS) > Secure your API landscape
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/protect-your-endpoints/web-and-api-security-waas/secure-your-api-landscape
Products: cortex-xdr
Summary: Discover, assess, monitor, and protect API traffic, endpoints, and specifications in Cortex XDR.
Part: 8 of 8
Legacy Exception rules enable you to configure an exception to prevention and protection modules on workloads for selected profiles.

Items included in allow lists may continue to generate Cortex XDR security events. If you want to exclude event reporting, configure this on the **Issue Exclusions** page (**Settings** → **Exception Configurations** → **Issue Exclusions**).

1. Select **Cases & Issues** → **Issues**.
2. Locate an issue from which you can create an exception rule, and right-click it.
3. Select **Manage Issue** → **Create Issue Exception**.
4. Select the items that you want to be included in the exception rule:
   * **Domain**: The domain to be excluded by the rule. For example, google.com
   * **Path**: The path to files or folders to be excluded by the rule.
   * **User-Agent**: The application's User-Agent ID to be excluded by the rule. For example, a User-Agent ID for the curl application could be `curl/7.68.0`
   * **IP address**: The IP address to be excluded by the rule.
5. Select an option for **Exception Scope**:
   * **Global**: Apply the exception rule globally for all workloads.
   * **Profile**: Apply the rule only to workloads mapped to the profile selected in the next step.
6. If you selected **Profile**, select a profile from the **Exception Profile Name** list.
7.  Click **Create**.

    Your rule is created, and can be viewed at the following location: **Settings** → **Exceptions Configuration** → **Legacy Agent Exceptions**.

**Additional workload management tasks**

Several management activities that can be performed on workloads are accessible from **Inventory** → **Endpoints** → **All Endpoints** and from **Inventory** → **Endpoints** → **Groups**. On these pages, select one or more workloads, and right-click to access the available actions and configuration options.

### API specification inventory

Cortex XDR offers the option to import API specifications that comply with the [OpenAPI](https://www.openapis.org/) format, including format, file structure, and data types.

In addition to observing API traffic, Cortex XDR scans AWS and Azure API gateways, and extracts the API specification files. Once the specification files are in the inventory, Cortex XDR scans them for misconfigurations and vulnerabilities, providing insights into your API landscape.

Use Cortex XDR to validate live traffic against specifications and alert on surface deviations, undocumented endpoints, or security gaps.

The following table describes the fields that are available for each API specification.

- Sources: User
- Sources: API Gateway Configuration
- Asset Name: Asset name is obtained from the `title` field in the specification.
- Servers List: This field is automatically filled if the specification contains the server URL or host. You must manually add the URL or host address if there is no URL or host in the specification.
> **Note:**
> Even if you have already imported the specification, you can edit the API specification in Cortex XDR and add or update the server list.
 |
| API Versions         | API version obtained from the API specification.                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Associated Endpoints | Shows the number of endpoints that match the specification.
You can right-click and select **View Associated Endpoints** to see the matched paths in the **API Endpoints** table.
                                                                                                                                                                                                                                           |
| Format & Version     | OpenAPI or Swagger and the relative version.                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Spec File Name       | Specification file name that was imported to Cortex XDR.                                                                                                                                                                                                                                                                                                                                                                                                           |
| Findings             | The total number of findings is broken down by severity, and findings with a severity of high trigger an issue.                                                                                                                                                                                                                                                                                                                                                    |
| Status               | Indicates if the specification is:
- Unknown
- Active
- Recently Active
- Inactive
- Deleted
                                                                                                                                                                                                                                                                                                                         |

Click the API asset to open the side card. Each tab includes detailed information from the parsed data of the API.

You can add **Comments** ([image: api_specification_comments.png]) to the specification, providing additional context about the API endpoints or other relevant information.

**Overview**

Shows the highlights and properties of the API endpoint asset.

| Field | Description |
| --- | --- |
| Asset ID | API asset ID. |
| Provider | Gateway provider: |
- GCP
- AWS
- Azure
- On Prem
                                                                                                                                                                                                                        |
| Asset Category        | API Endpoint or API Specification                                                                                                                                                                                                                                                                              |
| Account ID            | Account ID of the API specification.                                                                                                                                                                                                                                                                           |
| Asset Groups          | Indicates the asset group that the API is associated with. For more information, go to [Asset groups](../../detect-investigate-and-respond-to-threats/asset-management/asset-groups.md).                                                                                                                          |
| Cases/Issues/Findings | The page shows issues and cases.
The link from the number opens the page where you can review the details. Refer to **Cases and issues** for detailed information.
You can view all API security issues and cases detected by Cortex XDR.
                                      |
| Evidence              | Shows findings that provide visibility into the risks and vulnerabilities of your API landscape. By continuously analyzing findings, you can maintain an up-to-date view of the API asset’s security posture and support more informed decision-making for detection, prioritization, and remediation efforts. |

An issue is generated when the following **Detection Method** is triggered.

| Deployment option | Detection Method and Type | Description |
| --- | --- | --- |
| Agentless for Posture | **Detection Method**: API Posture Scanner | If Cortex XDR detects security vulnerabilities or compliance issues in the posture of an API during scanning, an issue is generated. |
The issue includes specification static scan findings relevant to the issue.
 |

**Code**

The schema shows the actual API specification that includes the basic information of the API, the API path, method, and parameters.

**Insights**

At a glance, we see a graphical representation of the specification scan results by severity and by category.

You can filter in by severity or by category. Drill down to view details of the selected scan result.

The specification scan results by severity table include the following information:

| Field | Description |
| --- | --- |
| Severity | Indicates the severity of the scan result issue. |
| Category | API category. The options are: |
- Access Control
- Networking and Firewall
- Insecure Configurations
- Data
- Encryption
- Structure and Semantics
 |
| Name              | Name of API specification.                                                                                                                                                                            |
| Description       | Details of the scan results.                                                                                                                                                                          |
| Modification Time | Time stamp of when the API specification was modified                                                                                                                                                 |
| Finding ID        | For every vulnerability, a finding is created.                                                                                                                                                        |

You can drill down by clicking a severity to see the details/information of the findings (vulnerabilities).

- Severity: Critical/High/Medium/Low
- Info
                                                                                    |
| Category               | API category.                                                                                                                              |
| Link to OpenAPI checks | .[OpenAPI](https://www.openapis.org/) page of the scan results item includes a description of the issue and a link to **Details** You can: |
| Description            | Details of the scan results.                                                                                                               |
| Scan Result Issue      | Refers to the number of findings.                                                                                                          |
| Scan Results           | Shows the findings in the API request. The issue is highlighted.                                                                           |

#### Import API specification

Cortex XDR enables you to import YAML or JSON files. After importing the file, Cortex XDR analyzes the data to identify vulnerabilities to help you effectively manage and enforce security measures.

How to import an API Specification

1. Go to Inventory → All Assets → APIs → **Specification**.
2. Click **Import API Specification**.
3.  Drop or browse for the API specification file and add the server of where the file is hosted. This field is automatically filled if the file contains the server URL or host. If there is no URL or host in the file, you must manually add the URL or host address.

    > **Note:**
> NoteEven if you already imported the file, you can edit the API asset and add or update the server list.

4.  Click **Import**.

    It can take up to 30 minutes to import the file.
