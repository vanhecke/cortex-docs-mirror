# GCP AlloyDB Cluster instance allows direct unencrypted connection
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALLOYDB_CLUSTER_INSTANCE
Clouds: GCP
FID: 60001538
FType: GCP AlloyDB Cluster instance allows direct unencrypted connection
GenFinding: yes
Tactic: TA0040 (TA0040)
Tech: T1486 (T1486)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-alloydb-cluster-instance-allows-direct-unencrypted-connection

## Description

GCP AlloyDB Cluster instances permitting unencrypted connections pose a significant security risk, exposing sensitive data in transit to eavesdropping and unauthorized access. The AlloyDB service allows both encrypted and unencrypted connections by default if SSL is not explicitly enabled. Disabling SSL introduces a major security risk, as all communication with the database instance occurs in plain text. Attackers can intercept this data easily, potentially leading to data breaches and unauthorized database modifications. A misconfiguration allowing unencrypted connections exposes sensitive data, impacting confidentiality and integrity. Enabling SSL is crucial to protect data in transit, ensuring only authorized users with properly authenticated connections can access the database. This practice aligns with industry best practices for securing database communication. To mitigate this, enforce SSL encryption on all AlloyDB Cluster instances. Configure the instance to only accept encrypted connections. Regularly audit configurations to ensure SSL remains enabled and verify all connections utilize SSL encryption.

## Remediation

Manual steps: AlloyDB Cluster Instance - Manual remediation steps: In the Google Cloud console, go to the AlloyDB Clusters page Click on a cluster that has reported an instance In the 'Overview' page, go to the 'Instances in your cluster' section, select an instance, and then click 'Edit' In the 'Edit primary instance' pane, under 'Network Security' Select an option other than 'Allow unencrypted connections' Click 'Update instance'.
