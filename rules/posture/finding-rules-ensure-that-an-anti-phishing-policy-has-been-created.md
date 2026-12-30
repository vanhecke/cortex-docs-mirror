# Ensure that an anti-phishing policy has been created

ID: posture/finding-rules-ensure-that-an-anti-phishing-policy-has-been-created
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Create an anti-phishing policy to protect against phishing attacks. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Note: Audit and Remediation guidance may focus on the Default policy however, if a Custom Policy exists in the organization's tenant then ensure the setting is set as outlined in the highest priority policy listed. To set the anti-phishing policy - Navigate to Microsoft 365 Defender https://security.microsoft.com. Click to expand Email & collaboration select Policies & rules Select Threat policies. Under Policies select Anti-phishing. Select the Office365 AntiPhish Default (Default) policy and click Edit protection settings. Set the Phishing email threshold to at least 2 - Aggressive. Under Impersonation• Check Enable mailbox intelligence (Recommended). Check Enable Intelligence for impersonation protection (Recommended). Under Spoof• Check Enable spoof intelligence (Recommended). Click Save. To create an anti-phishing policy using PowerShell: Connect to Exchange Online service using Connect-ExchangeOnline. Run the following Exchange Online PowerShell command: New-AntiPhishPolicy -Name Office365 AntiPhish Policy
