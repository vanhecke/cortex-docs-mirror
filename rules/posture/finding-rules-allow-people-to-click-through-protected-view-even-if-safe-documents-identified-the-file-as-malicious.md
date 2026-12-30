# Allow people to click through Protected View even if Safe Documents identified the file as malicious

ID: posture/finding-rules-allow-people-to-click-through-protected-view-even-if-safe-documents-identified-the-file-as-malicious
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

This setting allows users to click through Protected View even if Safe Documents identified the file as malicious. Recommended Value: Should be equal to [ false ]

## Response

Remediation Instructions: Log in to 'Microsoft Defender'. From the left panel, under 'Email & collaboration', select 'Policies & rules'. On the 'Policies & rules' page , select 'Threat policies'. On the 'Threat policies' page, under 'Policies' section select 'Safe Attachments' option. On the 'Safe attachments' page, select 'Global settings'/gear icon from the command bar. On the 'Global settings' panel, under the 'Turn on Safe Documents for Office clients. Only available with Microsoft 365 E5 or Microsoft 365 E5 Security license' section, select suggested value for 'Allow people to click through Protected View even if Safe Documents identified the file as malicious'. Click on 'Save'.
