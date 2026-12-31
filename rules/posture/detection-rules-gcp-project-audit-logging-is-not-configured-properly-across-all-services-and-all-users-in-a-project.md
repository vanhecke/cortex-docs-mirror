# GCP Project audit logging is not configured properly across all services and all users in a project
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_IAM_AUDIT_CONFIG
Clouds: GCP
FID: 60000269
FType: GCP Project audit logging is not configured properly across all services and all users in a project
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-project-audit-logging-is-not-configured-properly-across-all-services-and-all-users-in-a-project

## Description

Inadequate configuration of GCP project audit logging across all services and users leaves the environment vulnerable to undetected malicious activity and misconfigurations. The policy assesses the completeness of Cloud Audit Logging, encompassing all services and users within a project. Insufficient logging allows attackers to perform unauthorized actions, such as data exfiltration or privilege escalation, without leaving a traceable audit trail. Lack of comprehensive logging hinders incident response and forensics investigations. A misconfiguration in audit logging jeopardizes data integrity and confidentiality, leading to potential regulatory non-compliance and reputational damage. Complete audit logging ensures accountability and aids in detecting and responding to security incidents promptly, enabling timely remediation and minimizing potential impact. To mitigate this, enforce comprehensive Cloud Audit Logging across all GCP services and for all users, ensuring no exceptions are made. Regularly review and update audit logging configurations to reflect evolving security needs and incorporate new services. Implement a system for monitoring and alerting on audit log gaps to promptly address any misconfigurations.

## Remediation

To read the project's IAM policy and store it in a file run a command: gcloud projects get-iam-policy [PROJECT_ID] > /tmp/policy.yaml Edit policy in /tmp/policy.yaml, adding or changing only the audit logs configuration to: auditConfigs: - auditLogConfigs: - logType: DATA_WRITE - logType: DATA_READ service: allServices Note: Make sure 'exemptedMembers:' is not set, as audit logging should be enabled for all the users. To set audit config run: gcloud projects set-iam-policy [PROJECT_ID] /tmp/policy.yaml
