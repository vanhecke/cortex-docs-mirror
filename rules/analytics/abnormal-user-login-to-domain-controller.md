# Abnormal User Login to Domain Controller

ID: analytics/abnormal-user-login-to-domain-controller
Severity: Informational
Type: analytics_bioc
MITRE: Valid Accounts (T1078), Use Alternate Authentication Material (T1550)
Tactics: Lateral Movement (TA0008), Privilege Escalation (TA0004)
Data sources: XDR Agent
Modules: Identity Analytics

A user account has successfully logged on to a Domain Controller (DC), generating a Windows Event Log. This may be a sign of DC and Active Directory (AD) compromise.

## Goal

A malicious user may attempt to access a domain controller to access and control Active Directory.

## Response

Ensure that the user is not a Domain Admin account. By default, Administrator groups have permission to access the domain controller. Check if the user is a service account that accesses a domain controller as part of its normal behavior. Verify that the user is not authenticating to group policy.

## Variation 1: Rare RDP User Login to Domain Controller by an Abnormal Department

Name: Rare RDP User Login to Domain Controller by an Abnormal Department
Severity: Medium
Description: A user account has successfully interactively logged on to a Domain Controller (DC), generating a Windows Event Log. This may be a sign of DC and Active Directory (AD) compromise.

## Variation 2: Abnormal RDP User Login to Domain Controller

Name: Abnormal RDP User Login to Domain Controller
Severity: Low
Description: A user account has successfully interactively logged on to a Domain Controller (DC), generating a Windows Event Log. This may be a sign of DC and Active Directory (AD) compromise.

## Variation 3: RDP User Login to Domain Controller

Name: RDP User Login to Domain Controller

## Variation 4: Abnormal User Login to Domain Controller by an Abnormal Department

Name: Abnormal User Login to Domain Controller by an Abnormal Department
