# Abnormal SMB activity to multiple hosts
Sev: Low
Tactic: Lateral Movement (TA0008)
Tech: Remote Services (T1021)
ReqData: XDR Agent
Tags: NDR Lateral Movement Analytics
ActP: 14 Days
TestP: 5 Hours
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/abnormal-smb-activity-to-multiple-hosts

## Description

An endpoint performed a new, unfamiliar SMB activity to multiple hosts on the network.

## Attacker's goals

An adversary may use different protocols to enumerate and plan its lateral movement over the network.

## Investigative actions

Verify if the host is a newly deployed server that consists of SMB services to multiple hosts. Verify the legitimacy of the actor process (and its causality) that initiated this SMB traffic.

## Variations (fields that differ from the rule above)

### Highly rare SMB activity to multiple hosts

**Description:**
An endpoint performed a new, and highly rare, SMB activity to multiple hosts on the network.

### Highly rare SMB activity to multiple hosts
Sev: Medium

**Description:**
An endpoint performed a new, and highly rare SMB activity to multiple hosts on the network.

### Abnormal SMB activity to multiple hosts
Sev: Medium

### Abnormal SMB activity to multiple hosts
