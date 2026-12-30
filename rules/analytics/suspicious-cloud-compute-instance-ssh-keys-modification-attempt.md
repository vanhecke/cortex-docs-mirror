# Suspicious cloud compute instance SSH keys modification attempt

ID: analytics/suspicious-cloud-compute-instance-ssh-keys-modification-attempt
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation: SSH Authorized Keys (T1098.004), Remote Services: Cloud Services (T1021.007), Remote Services: Direct Cloud VM Connections (T1021.008)
Tactics: Persistence (TA0003), Lateral Movement (TA0008)
Data sources: AWS Audit Log, Azure Audit Log, Gcp Audit Log
Modules: Cloud
Tags: Cloud Lateral Movement Analytics

An identity attempted to modify the SSH keys of a single compute instance. This may indicate an attacker's attempt to maintain persistence on the cloud instance.

## Goal

Maintain persistence on a compromised compute instance. Escalate local privileges to gain root on compute instance.

## Response

Investigate if SSH keys were modified or added at the instance or project level. Investigate which permissions were obtained as a result of the SSH keys modification.

## Variation 1: Suspicious cloud compute instance SSH keys modification attempt by an identity with high administrative activity

Name: Suspicious cloud compute instance SSH keys modification attempt by an identity with high administrative activity
Description: An identity attempted to modify the SSH keys of a single compute instance. The identity has high administrative activity This may indicate an attacker's attempt to maintain persistence on the cloud instance.

## Variation 2: Instance SSH keys were modified for the first time in the cloud provider

Name: Instance SSH keys were modified for the first time in the cloud provider
Severity: High
Description: An identity has modified the SSH keys of an instance for the first time in the cloud provider. This may indicate an attacker's attempt to maintain persistence on the cloud instance.

## Variation 3: Suspicious cloud compute instance SSH keys modification by a service account

Name: Suspicious cloud compute instance SSH keys modification by a service account
Severity: Medium
Description: A service account has modified the SSH keys of a single compute instance. This may indicate an attacker's attempt to maintain persistence on the cloud instance.

## Variation 4: Suspicious cloud compute instance SSH keys modification

Name: Suspicious cloud compute instance SSH keys modification
Description: An identity has modified the SSH keys of a single compute instance. This may indicate an attacker's attempt to maintain persistence on the cloud instance.

## Variation 5: Suspicious GCP project level metadata modification by a service account

Name: Suspicious GCP project level metadata modification by a service account
Severity: Low
Description: A service account has modified the metadata of the entire instances in the project. This may indicate an attacker's attempt to perform lateral movement within the project.

## Variation 6: Suspicious GCP project level metadata modification

Name: Suspicious GCP project level metadata modification
Description: An identity account has modified the metadata of the entire instances in the project. This may indicate an attacker's attempt to perform lateral movement within the project.

## Variation 7: Suspicious GCP project level metadata modification attempt

Name: Suspicious GCP project level metadata modification attempt
Description: An identity account has modified the metadata of the entire instances in the project. This may indicate an attacker's attempt to perform lateral movement within the project.
