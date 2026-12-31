# OCI Event Rule and Notification does not exist for Identity Provider Group (IdP) group mapping changes
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_COMPARTMENT
Clouds: OCI
FID: 60000463
FType: OCI Event Rule and Notification does not exist for Identity Provider Group (IdP) group mapping changes
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-event-rule-and-notification-does-not-exist-for-identity-provider-group-idp-group-mapping

## Description

Unauthorized modifications to Identity Provider (IdP) group mappings in Oracle Cloud Infrastructure (OCI) can lead to unauthorized access and data breaches. OCI lacks event monitoring for these critical configuration changes. The OCI Identity and Access Management (IAM) service manages user access and group memberships. Changes to IdP group mappings directly affect user permissions within OCI. Without proper monitoring, malicious actors could alter these mappings, granting themselves elevated privileges or compromising sensitive resources. This lack of oversight increases the risk of privilege escalation and data exfiltration. Successful exploitation of this misconfiguration could result in complete account takeover, unauthorized access to sensitive data, and disruption of services. Continuously monitoring IdP group mapping changes is crucial for maintaining a strong security posture and ensuring the integrity of the OCI environment. This allows for immediate detection and response to unauthorized activity. Implement an OCI Event Rule and Notification to monitor changes in IdP group mappings. Configure alerts to trigger on any modifications. Regularly review these logs to identify and address suspicious activity promptly. Establish a process for approving all IdP group mapping changes, ensuring all modifications are authorized and documented.

## Remediation

Manual steps: OCI Compartment - Manual remediation steps: Login to the OCI Console Type the Event into the Search box at the top of the Console. Click the Event Service from the Services submenu Select the compartment that should host the rule Click Create Rule Provide a Display Name and Description Create a Rule Condition by selecting Identity in the Service Name Drop-down and selecting Idp Group Mapping - Create, Idp Group Mapping - Delete and Idp Group Mapping - Update In the Actions section select Notifications as Action Type Select the Compartment that hosts the Topic to be used. Select the Topic to be used Optionally add Tags to the Rule Click Create Rule
