# Abnormal User Login to Domain Controller
Sev: Informational
Tactic: Lateral Movement (TA0008); Privilege Escalation (TA0004)
Tech: Valid Accounts (T1078); Use Alternate Authentication Material (T1550)
ReqData: XDR Agent
DetMods: Identity Analytics
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/abnormal-user-login-to-domain-controller

## Description

A user account has successfully logged on to a Domain Controller (DC), generating a Windows Event Log. This may be a sign of DC and Active Directory (AD) compromise.

## Attacker's goals

A malicious user may attempt to access a domain controller to access and control Active Directory.

## Investigative actions

Ensure that the user is not a Domain Admin account. By default, Administrator groups have permission to access the domain controller. Check if the user is a service account that accesses a domain controller as part of its normal behavior. Verify that the user is not authenticating to group policy.

## Variations (fields that differ from the rule above)

### Rare RDP User Login to Domain Controller by an Abnormal Department
Sev: Medium

**Description:**
A user account has successfully interactively logged on to a Domain Controller (DC), generating a Windows Event Log. This may be a sign of DC and Active Directory (AD) compromise.

### Abnormal RDP User Login to Domain Controller
Sev: Low

**Description:**
A user account has successfully interactively logged on to a Domain Controller (DC), generating a Windows Event Log. This may be a sign of DC and Active Directory (AD) compromise.

### RDP User Login to Domain Controller

### Abnormal User Login to Domain Controller by an Abnormal Department
