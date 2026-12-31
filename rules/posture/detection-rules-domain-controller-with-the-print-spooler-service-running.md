# Domain Controller with the print spooler service running
Sev: Medium
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: SERVER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0004 (TA0004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/domain-controller-with-the-print-spooler-service-running

## Description

Identifies Domain Controllers where the Print Spooler service is active. This service is not required for Domain Controller functionality and poses a security risk.

## Remediation

Disable the Print Spooler service on the Domain Controller. Run 'Stop-Service Spooler' and 'Set-Service Spooler -StartupType Disabled' in PowerShell. Domain Controllers rarely need print services, and the Print Spooler has been exploited in attacks such as PrintNightmare.
