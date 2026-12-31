# Abnormal SMB scanning activity to multiple hosts
Sev: Informational
Tactic: Reconnaissance (TA0043)
Tech: Active Scanning (T1595)
ReqData: XDR Agent
ActP: 14 Days
TestP: 20 Minutes
DedupP: 2 Days
src: analytics-alerts/alerts-by-name/abnormal-smb-scanning-activity-to-multiple-hosts

## Description

An endpoint performed a new, unfamiliar SMB scanning activity to multiple hosts on the network.

## Attacker's goals

An adversary may use different protocols to enumerate and plan its lateral movement over the network.

## Investigative actions

Verify if the host is a newly deployed server that consists of SMB services to multiple hosts or periodic network mapping services. Verify the legitimacy of the actor process (and its causality) that initiated this SMB traffic.

## Variations (fields that differ from the rule above)

### Highly rare SMB scanning activity to multiple hosts
Sev: Low

**Description:**
An endpoint performed a new, and highly rare, SMB scanning activity to multiple hosts on the network.

### Highly rare SMB scanning activity to multiple hosts
Sev: Low

**Description:**
An endpoint performed a new, and highly rare SMB scanning activity to multiple hosts on the network.

### Abnormal SMB scanning activity to multiple hosts
Sev: Low

### Abnormal SMB scanning activity to multiple hosts
Sev: Low
