# Domain without LAPS installed
Sev: High
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: AD_DOMAIN
Clouds: ON_PREM
GenFinding: no
Tactic: TA0008 (TA0008); TA0006 (TA0006)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/domain-without-laps-installed

## Description

Identifies domains that do not have LAPS (Local Administrator Password Solution) installed. Without LAPS, local admin passwords are often shared across machines, enabling lateral movement.

## Remediation

Deploy Microsoft LAPS in the domain. Install the LAPS schema extension, configure GPO settings, and deploy the LAPS client to all domain-joined computers. Windows LAPS is built into Windows Server 2019+ and Windows 10/11 with April 2023 updates.
