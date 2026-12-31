# AWS DocumentDB cluster deletion protection is disabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_DOCUMENT_DB_DATABASE_CLUSTER
Clouds: AWS
FID: 60000714
FType: AWS DocumentDB cluster deletion protection is disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-documentdb-cluster-deletion-protection-is-disabled

## Description

AWS DocumentDB clusters lacking deletion protection are vulnerable to accidental or malicious deletion, leading to significant data loss. AWS DocumentDB's deletion protection setting controls whether a cluster can be deleted. Disabling this protection removes a crucial safeguard against unintended data loss. An attacker could exploit this misconfiguration to delete a cluster, resulting in data loss and potential service disruption. The impact of this misconfiguration includes complete data loss, significant service downtime, and potential business disruption. Enabling deletion protection is a critical preventative measure that ensures data resilience against accidental or malicious actions. To mitigate this risk, ensure deletion protection is enabled for all production AWS DocumentDB clusters. Regularly review cluster configurations to verify this setting remains enabled. Implement strong access controls and monitor for unauthorized changes to cluster settings.

## Remediation

Manual steps: Amazon DocumentDB Database Cluster - Manual remediation steps: Sign in to the AWS console Select the region, from the region drop-down, for which the alert is generated Navigate to Amazon DocumentDB Dashboard Select the reported DocumentDB cluster From top right 'Actions' drop down list select 'Enable deletion protection' Schedule the modifications and click on 'Modify cluster'
