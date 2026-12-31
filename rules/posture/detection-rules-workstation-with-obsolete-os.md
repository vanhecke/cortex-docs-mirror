# Workstation with obsolete OS
Sev: Low
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_MACHINE_ACCOUNT
Clouds: ON_PREM
GenFinding: no
Tactic: TA0001 (TA0001)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/workstation-with-obsolete-os

## Description

Identifies workstation machine accounts running operating systems that are no longer supported by Microsoft (e.g. Windows 7, 8, XP). Workstations running older OS versions pose a significant risk as they no longer receive security patches.

## Remediation

Upgrade the workstation to a supported Windows version. If the workstation cannot be upgraded immediately, isolate it from the network and implement compensating controls. Decommission the workstation if it is no longer needed and remove its computer account from Active Directory.
