# AWS Neptune cluster deletion protection is disabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_NEPTUNE_DATABASE_CLUSTER
Clouds: AWS
FID: 60000716
FType: AWS Neptune cluster deletion protection is disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-neptune-cluster-deletion-protection-is-disabled

## Description

AWS Neptune clusters lacking deletion protection are vulnerable to accidental or malicious deletion, leading to significant data loss and service disruption. This misconfiguration exposes sensitive data stored within the cluster to unauthorized access or irreversible destruction. Neptune clusters offer a deletion protection setting that, when disabled, allows anyone with sufficient permissions to delete the cluster. Without this safeguard, an attacker could potentially delete the cluster, disrupting operations and causing data loss. Accidental deletion by an administrator is also a significant risk. The impact of this misconfiguration includes complete data loss, service outage, and potential business disruption. Enabling deletion protection mitigates these risks by requiring explicit confirmation before deleting a cluster, providing an extra layer of security against accidental or malicious actions. This best practice ensures data resilience and business continuity. To remediate, enable deletion protection for all production Neptune clusters. Regularly review and audit the deletion protection status of all clusters. Implement strong access control policies to limit the number of users with permissions to modify cluster settings.

## Remediation

Manual steps: Amazon Neptune Database Cluster - Manual remediation steps: Sign in to the AWS console Select the region, from the region drop-down, for which the alert is generated Navigate to Neptune Dashboard Select the reported Neptune cluster Click on 'Modify' from top Under 'Deletion protection' select 'Enable deletion protection' Click on 'Continue' Schedule the modifications and click on 'Modify cluster'
