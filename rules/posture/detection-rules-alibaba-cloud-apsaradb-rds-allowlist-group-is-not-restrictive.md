# Alibaba Cloud ApsaraDB RDS allowlist group is not restrictive
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_RDS_INSTANCE
Clouds: ALIBABA_CLOUD
FID: 60000359
FType: Alibaba Cloud ApsaraDB RDS allowlist group is not restrictive
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-apsaradb-rds-allowlist-group-is-not-restrictive

## Description

Untrusted IP addresses accessing Alibaba Cloud ApsaraDB RDS instances pose a significant security risk, potentially leading to data breaches or service disruptions. ApsaraDB RDS allowlist groups should be configured restrictively to only permit access from trusted IP addresses. Using overly permissive settings, such as '0.0.0.0/0', exposes the database to unauthorized access from the internet. ApsaraDB RDS allows network access control through allowlist groups. Failure to restrict access using this feature leaves the database vulnerable to attacks from untrusted IPs. Attackers could exploit this misconfiguration to gain unauthorized access, potentially leading to data exfiltration, modification, or deletion, and ultimately disrupting service availability. The impact of this misconfiguration is substantial, ranging from unauthorized data access and modification to complete database compromise. Restrictive allowlists are crucial for maintaining data confidentiality, integrity, and availability. By limiting access to only trusted sources, organizations can significantly reduce their attack surface and protect sensitive data. Implement a least privilege access model for your ApsaraDB RDS instances. Regularly review and update allowlist groups, ensuring only necessary IP addresses are granted access. Avoid using overly broad IP ranges like '0.0.0.0/0'. Instead, specify precise IP addresses or IP ranges of trusted sources. Regularly audit the allowlists to remove obsolete entries.

## Remediation

Manual steps: Alibaba ApsaraDB for RDS - Manual remediation steps: Log in to Alibaba Cloud Portal Go to ApsaraDB for RDS In the left-side navigation pane, click on 'Instances' Choose the reported instance, click on 'Manage' In the left-side navigation pane, click on 'Whitelist and SecGroup' In the 'Whitelist and SecGroup' section, click 'Modify' on the 'Whitelist Settings' setting which has IP address 127.0.0.1 or 0.0.0.0/0 and update the restrictive IP address in the box as per your requirement. Click on 'Ok'
