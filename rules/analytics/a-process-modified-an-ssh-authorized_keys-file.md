# A process modified an SSH authorized_keys file

ID: analytics/a-process-modified-an-ssh-authorized_keys-file
Severity: Informational
Type: analytics_bioc
MITRE: Account Manipulation: SSH Authorized Keys (T1098.004)
Tactics: Persistence (TA0003)
Data sources: XDR Agent with eXtended Threat Hunting (XTH)
Tags: Kubernetes - AGENT, Containers, Generic Persistence Analytics

A process modified an SSH authorized_keys file, which is used in SSH authentication. An attack can add or remove an SSH key to gain access to a targeted host.

## Goal

Adversaries use this to ensure that they possess the corresponding private key and may log in as an existing user via SSH.

## Response

Check the file modification, try to understand the impact of the related processes and network connections.

## Variation 1: A process modified an SSH authorized_keys2 file

Name: A process modified an SSH authorized_keys2 file
Severity: Low

## Variation 2: A process modified an SSH authorized_keys file from within a Kubernetes Pod

Name: A process modified an SSH authorized_keys file from within a Kubernetes Pod
Severity: Low

## Variation 3: Unpopular process modified the SSH authorized_keys file

Name: Unpopular process modified the SSH authorized_keys file
Severity: Low
Description: An unpopular process modified the SSH authorized_keys file.
