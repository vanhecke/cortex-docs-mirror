# Configure common attachments filter properly

ID: posture/finding-rules-configure-common-attachments-filter-properly
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

There are certain types of files that are riskier to send and receive via email due to the likelihood that they contain malware (for example, executable files). To make sure these file types don't get through, enable the common attachment filter. You can use the default list of file types or customize it. The default file types are: .ace, .ani, .app, .docm, .exe, .jar, .reg, .scr, .vbe, .vbs. Messages with the specified attachment types are treated as malware and are automatically quarantined. Recommended Value: Should be equal to [ true ]

## Response

Remediation Instructions: Click the link above to reach the Microsoft Secure Score page. Select the Improvement action “Configure common attachments filter properly”. Click on the tab titled “Implementation” for remediation instructions.
