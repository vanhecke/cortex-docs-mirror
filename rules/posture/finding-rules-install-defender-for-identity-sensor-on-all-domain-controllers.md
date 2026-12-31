# Install Defender for Identity Sensor on all Domain Controllers
Sev: High
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000307
FType: Install Defender for Identity Sensor on all Domain Controllers is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/install-defender-for-identity-sensor-on-all-domain-controllers

## Description

Install Defender for Identity Sensor on all Domain Controllers, Improves threat detection and response by installing Defender for Identity Sensor on all Domain Controllers. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Go to the sensor page in Settings you can view the already installed sensors in your environment and download the install package to deploy them on your remaining domain controllers. You will be scored as a percentage of your deployment progress.
