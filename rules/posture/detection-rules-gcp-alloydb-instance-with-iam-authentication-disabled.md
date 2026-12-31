# GCP AlloyDB instance with IAM authentication disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALLOYDB_CLUSTER_INSTANCE
Clouds: GCP
FID: 60001541
FType: GCP AlloyDB instance with IAM authentication disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-alloydb-instance-with-iam-authentication-disabled

## Description

GCP AlloyDB instances lacking IAM authentication are susceptible to unauthorized access. Disabling IAM authentication relies solely on database passwords for access, increasing the risk of breaches via password compromise or leaks. AlloyDB's IAM authentication integrates with Google Cloud's Identity and Access Management system, enabling granular control over database access. Without IAM, security relies on password management alone, which is vulnerable to brute-force attacks, phishing, or weak password policies. This misconfiguration exposes sensitive data within the database to unauthorized individuals or malicious actors. The impact of this misconfiguration includes data breaches, unauthorized database modifications, and potential service disruptions. Enabling IAM authentication provides a more secure authentication method by leveraging the robust security features of GCP's IAM system, minimizing the risk of unauthorized access and improving overall security posture. To mitigate this, ensure IAM authentication is enabled on all AlloyDB instances. Regularly review and update IAM permissions to ensure only authorized users and service accounts have access. Implement strong password policies and multi-factor authentication (MFA) for all database users, even when IAM authentication is enabled, as an additional layer of security.

## Remediation

Manual steps: AlloyDB Cluster Instance - Manual remediation steps: In the Google Cloud console, go to the AlloyDB Clusters page Click on a cluster that has reported an instance In the 'Overview' page, go to the 'Instances in your cluster' section, select an instance, and then click 'Edit' Navigate to 'ADVANCED CONFIGURATION OPTIONS' section Under 'Flags,' click on 'Add a Database flag', and then select 'alloydb.iam_authentication' flag from the 'New database flag' Provide 'ON' as value for the flag. Click 'Done'.
