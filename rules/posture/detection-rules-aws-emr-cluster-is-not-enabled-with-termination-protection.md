# AWS EMR cluster is not enabled with termination protection
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EMR_CLUSTER
Clouds: AWS
FID: 60001485
FType: AWS EMR cluster is not enabled with termination protection
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-emr-cluster-is-not-enabled-with-termination-protection

## Description

AWS EMR clusters with termination protection disabled will poses a significant risk, leading to potential data loss and service disruption. AWS EMR clusters lacking termination protection are vulnerable to accidental deletion through the console, CLI, or API. Such accidental deletion can cause substantial downtime and data loss, especially for critical, long-running clusters. Untrusted users or malicious actors could exploit this misconfiguration to disrupt services or exfiltrate data. The impact of this misconfiguration includes significant service outages, data loss, and potential financial repercussions from business disruption. Enabling termination protection is crucial for maintaining business continuity and data integrity by adding an extra layer of security against accidental or malicious cluster deletion. To mitigate this risk, enable termination protection on all AWS EMR clusters. Regularly review cluster configurations to ensure this setting remains enabled. Implement strong access controls to restrict who can disable termination protection, limiting access to authorized personnel only.

## Remediation

Manual steps: EMR Cluster - Manual remediation steps: To turn termination protection on for the AWS EMR cluster with the console, Perform the following actions: Sign in to the AWS Management Console, and open the Amazon EMR console at https://console.aws.amazon.com/emr Under EMR on EC2 in the left navigation pane, choose 'Clusters' Click on the cluster that is reported On the 'Properties' tab on the cluster details page, Under 'Cluster termination and node replacement' section click 'Edit' Select to use 'Termination protection' check box to turn the feature on or off Select 'Save changes' to confirm
