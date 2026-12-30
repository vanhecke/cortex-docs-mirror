# Visual Studio

Path: Cortex Cloud Application Security > Code Security > IDE > Visual Studio
Source: https://cortex-docs.paloaltonetworks.com/application-security/code-security/ide/visual-studio
Products: cortex-cloud, appsec
Summary: Find and fix security issues in Visual Studio before they reach pull requests.
Find and fix Infrastructure as Code (IaC) misconfigurations, exposed secrets, vulnerable and malicious open-source packages, and license violations directly inside Visual Studio before issues reach pull requests, CI pipelines, or deployed environments.

The Cortex Cloud extension for Visual Studio scans your solution using the embedded Cortex CLI and highlights issues directly in the IDE editor and dedicated tool windows. The extension covers the categories that Cortex Cloud scans itself. Code weaknesses, which Cortex Cloud receives from your third-party SAST tools rather than scanning, are reviewed in Cortex Cloud. See Code weaknesses from third-party SAST tools.

#### Scope and shift-left model

* Local shift-left scanning: The extension detects policy violations at the earliest lifecycle stage (IDE → PR → CI → Periodic → Runtime). Issues resolved in the IDE never reach PR or CI enforcement gates
* Evaluation and platform role: Code is evaluated locally against policies defined in Cortex Cloud. The IDE extension does not upload finding data to Cortex Cloud, create platform issues, block commits, or compute platform Urgency. Policy enforcement, pull request gating, and Urgency calculations are managed within Cortex Cloud

#### Supported scan categories

| Scanner category | Finding type | Detection scope |
| --- | --- | --- |
| IaC | IaC misconfigurations | Insecure defaults and policy violations in Terraform, CloudFormation, Kubernetes, Helm, ARM, Bicep, Dockerfile, Serverless, and Ansible templates. |
| Secrets | Exposed secrets | Hardcoded credentials, API keys, tokens, private keys, and passwords. |
| SCA | Vulnerabilities | Known CVEs in direct and transitive open-source dependencies. |
| SCA | Licenses | Open-source license noncompliance. |
| SCA | Operational risk | Package operational risks, such as unmaintained or deprecated packages. |
| SCA | Malicious packages | Open-source packages flagged as malicious or compromised. |

## System requirements

| Requirement | Supported value / specification |
| --- | --- |
| Operating system | Windows (64-bit) |
| Visual Studio edition | Visual Studio 2022 or Visual Studio 2026 (Community, Professional, or Enterprise) |
| Microsoft Edge WebView2 | Required for rendering the Home, Findings, and History views |
| Node.js | Version 22 or later (Required specifically for SCA vulnerability scans; other scanners run independently) |
| License | Active Cortex Cloud Application Security add-on license |
| Permissions | VIew or View/Edit permissions for CLI Tools |

#### Known limitations

* Running scans: Active scan operations cannot be canceled while in progress
* Findings from IDE scans are not uploaded to the tenant

### API key authentication setup

1. In Cortex Cloud, navigate to **Settings > Configurations > API Keys** (under Integrations).
2. Select **+ New Key**.
3. Set the security level to **Standard**.\
   Important: Scans will fail if the API key is set to Advanced.
4. Assign a role with permissions.
5. Copy and store the generated API key (displayed only once).
6. Copy the API Key ID from the ID column.
7. Select Copy API URL to record your tenant API endpoint URL.

\
Installation and connection configuration
-----------------------------------------

#### Step 1: Install the extension

1. On the top bar of Visual Studio, open **Extensions > Manage Extensions**.
2. Search for **Cortex Cloud**.
3. Click **Install** and restart Visual Studio when prompted.\
   Upon restart, the extension automatically loads and adds a Cortex Cloud output pane under **View > Output**.

#### Step 2: Configure tenant credentials

1. Navigate to **Tools > Options > Cortex Cloud > General**.
2. Under **Authentication**, enter the required parameters:
   * **Platform URL:** The tenant API endpoint URL you recorded with Copy API URL, for example `https://api-<customer>.xdr.<region>.paloaltonetworks.com/`
   * **API Key ID:** The value from the ID column
   * **API Key (secret):** The generated Standard API key
   * Under **Scanning** (optional) review **Scan on save** and **Enable MCP Scanning**. Both options are enabled by default
3. Select **OK**.

### Verify connection status

When settings are saved, the extension validates credentials against Cortex Cloud and displays a status banner:

* **Connected**: Cortex Cloud: credentials verified. You're connected. — The extension is ready to perform scans
* **Authentication error**: Cortex Cloud: could not authenticate with the provided credentials. Check your API URL and key. — Verify inputs and confirm the API key uses the Standard security level
* **Incomplete credentials**: Cortex Cloud: credentials incomplete. Enter your API URL, Key ID and secret in settings. — One or more mandatory fields are blank

**Credential security note**: The extension stores the secret key securely in Windows Credential Manager under CortexCloud:VisualStudio:SecretKey. The secret is masked in the settings panel.

\
Interface and core workflow
---------------------------

Access the main tool window via **Tools > Open Cortex Cloud or View > Other Windows > Cortex Cloud**.

- Home view: When not connected: Get started with Cortex Cloud, with a Connect account button (opens settings) and a disabled Run full scan button
- Home view: When connected: Run full scan
- Home view: While a scan is running: The button is disabled and reads Scanning .... A Learn more about the Cortex Cloud Visual Studio extension link appears at the bottom
- Findings view: Interactive category tree displaying detected findings, filter bar controls, and severity sorting options
- History view: Solution-level record of past full scans and scan-on-save executions with CLI command logs
- More actions (⋯): Provides Check Connection and Collect Support Logs diagnostic options
- Status strip: Bottom bar indicating active scanner background operations and progress state

### Next steps

Continue with the Visual Studio extension:

* [Suggested workflow](visual-studio/workflow.md)
* [Troubleshooting](visual-studio/troubleshooting.md)
