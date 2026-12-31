# Storage Asset with LLM Prompts History Is Publicly Accessible
Sev: Medium
Type: Detection
Cat: POSTURE
Module: AISPM
Assets: S3_BUCKET
Clouds: AWS
GenFinding: no
Tactic: TA0007 (TA0007)
Tech: T1619 (T1619)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/storage-asset-with-llm-prompts-history-is-publicly-accessible

## Description

The storage asset containing the history of LLM prompts has been identified as publicly accessible. This presents a significant security concern as it allows unauthorized individuals to access potentially sensitive, confidential, or proprietary data stored within the prompt history. Such exposure can lead to data breaches, misuse, or exploitation of the information, emphasizing the need for strict access controls and immediate corrective action to secure the asset.

## Remediation

Manual steps: S3 Bucket - Revoke Public Access to the S3 Bucket: Navigate to the Amazon S3 console. Select the bucket {entity}. Go to the Permissions tab. Under Block public access (bucket settings), ensure that all settings are enabled to block all public access. Under Access Control List (ACL), ensure that no public access is granted to the bucket. Under Bucket Policy, verify that the policy does not allow public access. If it does, edit the policy to remove the statements that grant public access. This procedure will revoke all public access to the bucket. S3 Bucket - Delete LLM prompt history from the bucket: Navigate to the Amazon S3 console. Select the bucket {entity}. Go to the Permissions tab. Under Objects, locate all files that contain LLM prompt history. Tick the box next to their names, and select Delete. Under Bucket Policy, verify that the policy does not allow public access. If it does, edit the policy to remove the statements that grant public access.
