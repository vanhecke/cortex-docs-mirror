# Alibaba Cloud RAM user has more than one active access keys
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ALIBABA_CLOUD_RAM_USER
Clouds: ALIBABA_CLOUD
FID: 60000365
FType: Alibaba Cloud RAM user has more than one active access keys
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1552 (T1552)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/alibaba-cloud-ram-user-has-more-than-one-active-access-keys

## Description

RAM users with multiple active access keys present a significant security risk in Alibaba Cloud. Having more than one active access key increases the likelihood of key compromise and unauthorized access to resources. Alibaba Cloud's Resource Access Management (RAM) allows users to manage access keys. Each key provides full access to the user's permissions. Maintaining multiple active keys increases the attack surface; a compromised key grants attackers complete access to all associated resources. This misconfiguration enables lateral movement and data breaches. The impact of this misconfiguration could be extensive, ranging from unauthorized resource modification and data exfiltration to complete account takeover. Limiting active access keys to one per user significantly reduces the risk of compromise and improves overall security posture. This best practice ensures that if one key is compromised, the attacker gains access to only one credential instead of multiple. To mitigate this risk, regularly review and delete unused access keys. Implement a process to automatically disable or delete access keys after a certain period of inactivity. Enforce a policy limiting the number of active access keys per user to one. This combination of proactive management and automated controls minimizes the security risk significantly.

## Remediation

Manual steps: Alibaba RAM User - Manual remediation steps: Login to Alibaba Cloud Portal Go to Resource Access Management In the left-side navigation pane, click 'Users' Select the reported user In the 'AccessKey' tab, under 'AccessKey' section In the list of access keys, Make a note on the access keys which is not used or not required as per your requirements. Click on 'Disable' On the 'Disable' popup window, click on 'Disable'
