# Abnormal SMB scanning activity to multiple hosts

ID: analytics/abnormal-smb-scanning-activity-to-multiple-hosts
Severity: Informational
Type: analytics
MITRE: Active Scanning (T1595)
Tactics: Reconnaissance (TA0043)
Data sources: XDR Agent

An endpoint performed a new, unfamiliar SMB scanning activity to multiple hosts on the network.

## Goal

An adversary may use different protocols to enumerate and plan its lateral movement over the network.

## Response

Verify if the host is a newly deployed server that consists of SMB services to multiple hosts or periodic network mapping services. Verify the legitimacy of the actor process (and its causality) that initiated this SMB traffic.

## Variation 1: Highly rare SMB scanning activity to multiple hosts

Name: Highly rare SMB scanning activity to multiple hosts
Severity: Low
Description: An endpoint performed a new, and highly rare, SMB scanning activity to multiple hosts on the network.

## Variation 2: Highly rare SMB scanning activity to multiple hosts

Name: Highly rare SMB scanning activity to multiple hosts
Severity: Low
Description: An endpoint performed a new, and highly rare SMB scanning activity to multiple hosts on the network.

## Variation 3: Abnormal SMB scanning activity to multiple hosts

Severity: Low

## Variation 4: Abnormal SMB scanning activity to multiple hosts

Severity: Low
