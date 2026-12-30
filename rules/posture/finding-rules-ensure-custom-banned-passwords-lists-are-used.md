# Ensure custom banned passwords lists are used

ID: posture/finding-rules-ensure-custom-banned-passwords-lists-are-used
Severity: Medium
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Ensure that your organization maintains and uses a custom list of banned passwords to enhance password security and prevent the use of easily guessable or commonly compromised passwords. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Create a custom banned password list: Navigate to Microsoft Entra ID admin center https://entra.microsoft.com/ Click to expand Microsoft Entra ID > Protect & Secure > Authentication methods Select Password protection Set Enforce custom list to Yes In Custom banned password list create a list using suggestions outlined in this document. Click Save NOTE: Below is a list of examples that can be used as a starting place. Check the references section for more. Brand names Product names Locations, such as company headquarters Company-specific internal terms Abbreviations that have specific company meaning
