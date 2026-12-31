# OCI Oracle Autonomous Database (ADB) access is not restricted to allowed sources or deployed within a Virtual Cloud Network
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_DATABASE_AUTONOMOUS_DATABASE
Clouds: OCI
FID: 60000930
FType: OCI Oracle Autonomous Database (ADB) access is not restricted to allowed sources or deployed within a Virtual Cloud Network
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1190 (T1190)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-oracle-autonomous-database-adb-access-is-not-restricted-to-allowed-sources-or-deployed

## Description

Oracle Autonomous Databases (ADBs) accessible from untrusted sources or deployed outside a Virtual Cloud Network (VCN) pose a significant security risk. Unauthorized access could lead to data breaches, modification, or deletion. The Autonomous Database service allows for flexible deployment options, including within a VCN or directly accessible via the public internet. However, deploying an ADB outside a VCN and without restricting access exposes it to attacks from any IP address. This misconfiguration bypasses network-level security controls and increases the attack surface. The impact of this misconfiguration could be severe, leading to data loss, regulatory fines, and reputational damage. Restricting access to approved sources via network segmentation and access control lists is essential for mitigating these risks, ensuring only authorized entities can interact with the sensitive data stored within the ADB. To remediate this, deploy all ADB instances within a VCN. Configure network security groups (NSGs) or other network access control lists to allow only trusted IP addresses or subnets to access the ADB. Regularly review and update these access control lists to reflect changes in authorized sources.

## Remediation

Manual steps: OCI Database Autonomous Database - Manual remediation steps: To configure the OCI Oracle Autonomous Database (ADB) access, refer to the following documentation: https://docs.oracle.com/en/cloud/paas/autonomous-database/serverless/adbsb/access-control-rules-autonomous.html#GUID-F0B59281-E545-48B1-BA49-1FD51B65D123
