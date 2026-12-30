# Azure Automation account is not configured with managed identity

ID: posture/detection-rules-azure-automation-account-is-not-configured-with-managed-identity
Severity: Medium
Type: Detection
MITRE: T1552 (T1552) (T1552)
Tactics: TA0006 (TA0006) (TA0006)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Azure Automation accounts lacking managed identities present a significant security risk. Untrusted applications or processes could potentially access sensitive resources if credentials are directly embedded within the Automation account's code. Azure Automation accounts utilize managed identities for authentication to Azure AD-supported services. Without a managed identity, secrets and credentials must be hardcoded, significantly increasing the risk of data breaches and unauthorized access. Attackers exploiting this misconfiguration could gain control of the Automation account and its associated resources. The impact of this misconfiguration is potentially severe, leading to unauthorized access, data exfiltration, and disruption of services. Employing managed identities eliminates the need for storing sensitive credentials within code, thereby reducing the attack surface and improving the overall security posture. To mitigate this risk, ensure all Azure Automation accounts are configured with a system-assigned or user-assigned managed identity. Regularly review and update the permissions granted to these identities, adhering to the principle of least privilege. This ensures that only necessary access is granted, minimizing the potential impact of a compromise.

## Response

Manual steps: Azure Automation Account - Manual remediation steps: To enable managed identity on an existing Azure Automation account, follow the below URL: https://docs.microsoft.com/en-us/azure/automation/quickstarts/enable-managed-identity
