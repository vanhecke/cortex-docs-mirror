# Domain Controller with obsolete OS
Sev: Low
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_MACHINE_ACCOUNT
Clouds: ON_PREM
GenFinding: no
Tactic: TA0001 (TA0001); TA0003 (TA0003)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/domain-controller-with-obsolete-os

## Description

Identifies Domain Controllers running operating systems that are no longer supported by Microsoft (e.g. Windows Server 2008, 2012). Domain Controllers running older OS versions pose a critical risk as they manage domain security and no longer receive security patches.

## Remediation

Plan and execute an upgrade of the Domain Controller to a supported Windows Server version. If the DC cannot be upgraded immediately, isolate it from the network as much as possible and implement compensating controls. Decommission the DC if it is no longer needed.
