# Ensure that an anti-phishing policy has been created
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000447
FType: Anti-phishing policy has been created is not ensured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-that-an-anti-phishing-policy-has-been-created

## Description

Create an anti-phishing policy to protect against phishing attacks. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Note: Audit and Remediation guidance may focus on the Default policy however, if a Custom Policy exists in the organization's tenant then ensure the setting is set as outlined in the highest priority policy listed. To set the anti-phishing policy - Navigate to Microsoft 365 Defender https://security.microsoft.com. Click to expand Email & collaboration select Policies & rules Select Threat policies. Under Policies select Anti-phishing. Select the Office365 AntiPhish Default (Default) policy and click Edit protection settings. Set the Phishing email threshold to at least 2 - Aggressive. Under Impersonation• Check Enable mailbox intelligence (Recommended). Check Enable Intelligence for impersonation protection (Recommended). Under Spoof• Check Enable spoof intelligence (Recommended). Click Save. To create an anti-phishing policy using PowerShell: Connect to Exchange Online service using Connect-ExchangeOnline. Run the following Exchange Online PowerShell command: New-AntiPhishPolicy -Name Office365 AntiPhish Policy
