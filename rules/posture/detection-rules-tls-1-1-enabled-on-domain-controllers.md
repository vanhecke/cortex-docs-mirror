# TLS 1.1 enabled on Domain Controllers
Sev: Low
Type: Detection
Cat: IDENTITY
Module: ITDR
Assets: SERVER
Clouds: ON_PREM
GenFinding: no
Tactic: TA0006 (TA0006)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/tls-1-1-enabled-on-domain-controllers

## Description

Identifies Domain Controllers where the legacy TLS 1.1 protocol is enabled. TLS 1.1 uses weak encryption algorithms and should be disabled in favor of TLS 1.2 or TLS 1.3.

## Remediation

Disable TLS 1.1 on the Domain Controller and ensure TLS 1.2 or higher is configured as the minimum supported protocol. Disable TLS 1.1 via the registry under HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.1\Server by setting 'Enabled' to 0 and 'DisabledByDefault' to 1. Verify that all applications and services support TLS 1.2+ before disabling.
