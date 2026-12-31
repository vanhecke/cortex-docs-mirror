# Suspicious cloud compute instance SSH keys modification attempt
Sev: Informational
Tactic: Persistence (TA0003); Lateral Movement (TA0008)
Tech: Account Manipulation: SSH Authorized Keys (T1098.004); Remote Services: Cloud Services (T1021.007); Remote Services: Direct Cloud VM Connections (T1021.008)
ReqData: AWS Audit Log; Azure Audit Log; Gcp Audit Log
DetMods: Cloud
Tags: Cloud Lateral Movement Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 5 Days
src: analytics-alerts/alerts-by-name/suspicious-cloud-compute-instance-ssh-keys-modification-attempt

## Description

An identity attempted to modify the SSH keys of a single compute instance. This may indicate an attacker's attempt to maintain persistence on the cloud instance.

## Attacker's goals

Maintain persistence on a compromised compute instance. Escalate local privileges to gain root on compute instance.

## Investigative actions

Investigate if SSH keys were modified or added at the instance or project level. Investigate which permissions were obtained as a result of the SSH keys modification.

## Variations (fields that differ from the rule above)

### Suspicious cloud compute instance SSH keys modification attempt by an identity with high administrative activity

**Description:**
An identity attempted to modify the SSH keys of a single compute instance. The identity has high administrative activity This may indicate an attacker's attempt to maintain persistence on the cloud instance.

### Instance SSH keys were modified for the first time in the cloud provider
Sev: High

**Description:**
An identity has modified the SSH keys of an instance for the first time in the cloud provider. This may indicate an attacker's attempt to maintain persistence on the cloud instance.

### Suspicious cloud compute instance SSH keys modification by a service account
Sev: Medium

**Description:**
A service account has modified the SSH keys of a single compute instance. This may indicate an attacker's attempt to maintain persistence on the cloud instance.

### Suspicious cloud compute instance SSH keys modification

**Description:**
An identity has modified the SSH keys of a single compute instance. This may indicate an attacker's attempt to maintain persistence on the cloud instance.

### Suspicious GCP project level metadata modification by a service account
Sev: Low

**Description:**
A service account has modified the metadata of the entire instances in the project. This may indicate an attacker's attempt to perform lateral movement within the project.

### Suspicious GCP project level metadata modification

**Description:**
An identity account has modified the metadata of the entire instances in the project. This may indicate an attacker's attempt to perform lateral movement within the project.

### Suspicious GCP project level metadata modification attempt

**Description:**
An identity account has modified the metadata of the entire instances in the project. This may indicate an attacker's attempt to perform lateral movement within the project.
