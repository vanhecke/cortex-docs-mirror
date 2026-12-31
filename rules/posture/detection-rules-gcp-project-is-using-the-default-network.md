# GCP project is using the default network
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_VPC_NETWORK
Clouds: GCP
FID: 60000152
FType: GCP project is using the default network
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-project-is-using-the-default-network

## Description

Default networks in GCP projects present a significant security misconfiguration. Using the default network exposes projects to increased attack surface and risks, hindering granular control over network traffic and security policies. The default network lacks inherent security features, such as firewall rules and IP restrictions. This allows untrusted IPs unrestricted access to resources within the project, increasing the risk of unauthorized access, data breaches, and lateral movement within the cloud environment. Failure to create custom networks disables crucial security controls. The impact of this misconfiguration can range from data exfiltration to complete system compromise. Custom networks allow for the implementation of fine-grained access control lists (ACLs), enabling organizations to enforce the principle of least privilege and mitigate risks. A tailored network architecture strengthens security posture. To mitigate this, create a custom Virtual Private Cloud (VPC) network with appropriate firewall rules and IP restrictions. Remove the default network, once the custom network is fully operational. Regularly review and update network security settings to maintain a robust security posture.

## Remediation

Manual steps: Google VPC Network - Manual remediation steps: Login to GCP Portal Goto VPC network (Left panel) Click on the reported default network Click on 'DELETE VPC NETWORK' Create a new VPC network according to your requirement More info: https://cloud.google.com/vpc/docs/vpc#firewall_rules
