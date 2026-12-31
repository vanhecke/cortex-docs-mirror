# GCP AlloyDB Instance with insecure password policy
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALLOYDB_CLUSTER_INSTANCE
Clouds: GCP
FID: 60001540
FType: GCP AlloyDB Instance with insecure password policy
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1110 (T1110)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-alloydb-instance-with-insecure-password-policy

## Description

Insecure password policies on GCP AlloyDB instances allow unauthorized access. Weak or easily guessable passwords increase the risk of database compromise. GCP AlloyDB instances utilize password-based authentication. A weak password policy increases the likelihood of brute-force or credential stuffing attacks leading to data breaches and unauthorized modifications. Failure to enforce strong passwords exposes the database to significant security risks. Compromised AlloyDB instances can result in data exfiltration, service disruption, and financial losses. Enforcing a robust password policy significantly reduces the risk of unauthorized access by requiring complex and regularly updated passwords. Implement a strong password policy for all AlloyDB instances. Ensure 'password.enforce_complexity', 'password.enforce_expiration', and 'password.enforce_password_does_not_contain_username' are set to 'on'. 'password.expiration_in_days' should be less than 90, 'password.min_pass_length' greater than or equal to 10, and 'password.min_uppercase_letters' and 'password.min_numerical_chars' should be at least 1. Regularly review and update password policies.

## Remediation

Manual steps: AlloyDB Cluster Instance - Manual remediation steps: In the Google Cloud console, go to the AlloyDB Clusters page Click on a cluster that has reported an instance In the 'Overview' page, go to the 'Instances in your cluster' section, select an instance, and then click 'Edit' Navigate to 'ADVANCED CONFIGURATION OPTIONS' section Under 'Flags,' click on 'Add a Database flag', and then select a flag from the 'New database flag' Provide a value for the flag. Click 'Done'.
