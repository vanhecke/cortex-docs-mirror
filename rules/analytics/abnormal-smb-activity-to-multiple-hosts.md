# Abnormal SMB activity to multiple hosts

ID: analytics/abnormal-smb-activity-to-multiple-hosts
Severity: Low
Type: analytics
MITRE: Remote Services (T1021)
Tactics: Lateral Movement (TA0008)
Data sources: XDR Agent
Tags: NDR Lateral Movement Analytics

An endpoint performed a new, unfamiliar SMB activity to multiple hosts on the network.

## Goal

An adversary may use different protocols to enumerate and plan its lateral movement over the network.

## Response

Verify if the host is a newly deployed server that consists of SMB services to multiple hosts. Verify the legitimacy of the actor process (and its causality) that initiated this SMB traffic.

## Variation 1: Highly rare SMB activity to multiple hosts

Name: Highly rare SMB activity to multiple hosts
Description: An endpoint performed a new, and highly rare, SMB activity to multiple hosts on the network.

## Variation 2: Highly rare SMB activity to multiple hosts

Name: Highly rare SMB activity to multiple hosts
Severity: Medium
Description: An endpoint performed a new, and highly rare SMB activity to multiple hosts on the network.

## Variation 3: Abnormal SMB activity to multiple hosts

Severity: Medium

## Variation 4: Abnormal SMB activity to multiple hosts
