# Ensure all forms of mail forwarding are blocked and/or disabled
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_365_TENANT
FID: 160000449
FType: Ensure all forms of mail forwarding are blocked and/or is disabled
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/ensure-all-forms-of-mail-forwarding-are-blocked-and-or-disabled

## Description

Block or disable all forms of mail forwarding to enhance email security. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: NOTE: In this control, remediation is carried out in two stages - Step 1 is manual and will not be monitored automatically by secure score, whereas Step 2 is monitored automatically: STEP 1: Transport rules To alter the mail transport rules so they do not forward email to external domains, use the Microsoft 365 Admin Center: Select Exchange to open the Exchange admin center. Select Mail Flow then Rules. For each rule that redirects email to external domains, select the rule and click the 'Delete' icon. To perform remediation you may also use the Exchange Online PowerShell Module: Connect to Exchange Online user Connect-ExchangeOnline. Run the following PowerShell command:Remove-TransportRule {entity} To verify this worked you may re-run the audit command as follows:Get-TransportRule Where-Object {$_.RedirectMessageTo -ne $null} ft Name,RedirectMessageTo STEP 2: Anti-spam outbound policy Configure an anti-spam outbound policy: Navigate to Microsoft 365 Defender https://security.microsoft.com/ Expand E-mail & collaboration then select Policies & rules. Select Threat policies > Anti-spam. Select Anti-spam outbound policy (default) Click Edit protection settings Set Automatic forwarding rules dropdown to Off - Forwarding is disabled and click Save Repeat steps 4-6 for any additional higher priority, custom policies.
