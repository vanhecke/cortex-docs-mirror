# A process modified an SSH authorized_keys file
Sev: Informational
Tactic: Persistence (TA0003)
Tech: Account Manipulation: SSH Authorized Keys (T1098.004)
ReqData: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Kubernetes - AGENT, Containers, Generic Persistence Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/a-process-modified-an-ssh-authorized_keys-file

## Description

A process modified an SSH authorized_keys file, which is used in SSH authentication. An attack can add or remove an SSH key to gain access to a targeted host.

## Attacker's goals

Adversaries use this to ensure that they possess the corresponding private key and may log in as an existing user via SSH.

## Investigative actions

Check the file modification, try to understand the impact of the related processes and network connections.

## Variations (fields that differ from the rule above)

### A process modified an SSH authorized_keys2 file
Sev: Low

### A process modified an SSH authorized_keys file from within a Kubernetes Pod
Sev: Low

### Unpopular process modified the SSH authorized_keys file
Sev: Low

**Description:**
An unpopular process modified the SSH authorized_keys file.
