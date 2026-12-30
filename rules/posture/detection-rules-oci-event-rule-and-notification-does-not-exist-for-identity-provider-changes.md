# OCI Event Rule and Notification does not exist for Identity Provider changes

ID: posture/detection-rules-oci-event-rule-and-notification-does-not-exist-for-identity-provider-changes
Severity: Informational
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Untrusted changes to Identity Provider configurations in Oracle Cloud Infrastructure (OCI) can lead to unauthorized access and data breaches. This lack of monitoring allows attackers to modify authentication settings undetected. OCI Identity and Access Management (IAM) allows managing users and groups, but lacks a default mechanism to track changes to Identity Providers. Without an event rule and notification, malicious actors could alter configurations, granting themselves or others illegitimate access to sensitive resources. This bypasses standard authentication procedures, potentially leading to data exfiltration or account takeover. The impact of this misconfiguration includes compromised accounts, data breaches, and disruption of services. Establishing an event rule and notification provides a crucial layer of security by alerting security teams to any unauthorized modifications, enabling swift remediation. Proactive detection is critical for maintaining the integrity and security of the OCI environment. Implement an OCI Event rule and notification to monitor changes to Identity Provider configurations. Configure the rule to trigger an alert when modifications occur. Ensure that the notification mechanism is properly set up to deliver alerts to the security team promptly. Regularly review and update the rule to maintain its effectiveness.

## Response

Manual steps: OCI Compartment - Manual remediation steps: Login to the OCI Console Type the Event into the Search box at the top of the Console. Click the Event Service from the Services submenu Select the compartment that should host the rule Click Create Rule Provide a Display Name and Description Create a Rule Condition by selecting Identity in the Service Name Drop-down and selecting Identity Provider - Create, Identity Provider - Delete and Identity Provider - Update In the Actions section select Notifications as Action Type Select the Compartment that hosts the Topic to be used. Select the Topic to be used Optionally add Tags to the Rule Click Create Rule
