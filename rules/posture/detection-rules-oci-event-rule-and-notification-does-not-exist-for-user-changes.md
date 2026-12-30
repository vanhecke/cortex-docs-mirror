# OCI Event Rule and Notification does not exist for user changes

ID: posture/detection-rules-oci-event-rule-and-notification-does-not-exist-for-user-changes
Severity: Informational
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Absence of event rules and notifications for user changes poses a critical security risk. Without proper monitoring, any modifications to user accounts, such as creation, deletion, or privilege escalation, will go unnoticed. This lack of visibility creates a window of opportunity for malicious actors to compromise user accounts and gain unauthorized access to sensitive resources. The impact of this misconfiguration could be severe, potentially leading to data breaches, financial losses, and reputational damage. Implementing event rules and notifications ensures a timely response to suspicious activities, enabling swift containment and minimizing potential harm. To mitigate this risk, establish event rules and notifications specifically tailored to monitor user account changes. Configure alerts to be triggered upon any modification, ensuring prompt investigation and remediation of potentially malicious activities.

## Response

Manual steps: OCI Compartment - Manual remediation steps: Login to the OCI Console Type the Event into the Search box at the top of the Console. Click the Event Service from the Services submenu Select the compartment that should host the rule Click Create Rule Provide a Display Name and Description Create a Rule Condition by selecting Identity in the Service Name Drop-down and selecting: User - Create, User - Delete, User - Update, User Capabilities - Update, User State - Update In the Actions section select Notifications as Action Type Select the Compartment that hosts the Topic to be used. Select the Topic to be used Optionally add Tags to the Rule Click Create Rule
