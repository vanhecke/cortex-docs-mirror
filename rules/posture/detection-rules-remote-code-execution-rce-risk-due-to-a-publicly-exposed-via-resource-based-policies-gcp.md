# Remote code execution (RCE) risk due to a publicly exposed (via resource based policies) GCP Cloud Function with Spring4Shell vulnerability
Sev: Critical
Type: Detection
Cat: POSTURE
Module: CSPM
Assets: GOOGLE_CLOUD_FUNCTION
Clouds: GCP
FID: 60001118
FType: Remote code execution (RCE) risk due to a publicly exposed (via resource based policies) GCP Cloud Function with Spring4Shell vulnerability
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/remote-code-execution-rce-risk-due-to-a-publicly-exposed-via-resource-based-policies-gcp

## Description

Publicly accessible GCP Cloud Functions with Spring4Shell vulnerabilities pose a significant remote code execution (RCE) risk. Exploiting this vulnerability allows attackers to execute arbitrary code on the affected function, potentially leading to data breaches, system compromise, and service disruption. Attackers could leverage publicly exposed Cloud Functions with Spring4Shell vulnerabilities by sending specially crafted HTTP requests. Successful exploitation grants them complete control over the function's execution environment, enabling data exfiltration, lateral movement within the GCP environment, and other malicious activities. This poses a severe risk to confidentiality, integrity, and availability. Mitigation involves immediately patching the Spring4Shell vulnerabilities ('CVE-2022-22965' and 'CVE-2022-22963') in the affected Cloud Functions. Restricting access to the Cloud Function by removing public access through resource-based policies is equally crucial. This ensures only authorized entities can interact with the function, significantly reducing the attack surface. To prevent future occurrences, implement rigorous security testing and vulnerability scanning for all Cloud Functions. Regularly review and tighten resource-based policies, ensuring least privilege access. Immediately revoke public access for any cloud function and apply necessary patches.

## Remediation

[PUBLIC_ACCESS] It is recommended to review and add appropriate, but restrictive roles before revoking access. To revoke access from 'allusers'/'allAuthenticatedUsers', follow the below mentioned steps: Login to GCP console Navigate to service 'Cloud Functions' Click on the function on which the alert is generated Go to tab 'PERMISSIONS' Review the roles to see if 'allusers'/'allAuthenticatedUsers' is present Click on the delete icon to revoke access from 'allusers'/'allAuthenticatedUsers' On Pop-up select the check box to confirm Click on 'REMOVE' [VULNERABILITY] Identify and access the reported resource affected by CVE-2022-22963 Perform thorough backups of software configurations and data before applying updates Refer below given URL to obtain more details on the vulnerability and fix https://nvd.nist.gov/vuln/detail/CVE-2022-22963 https://nvd.nist.gov/vuln/detail/CVE-2022-22965
