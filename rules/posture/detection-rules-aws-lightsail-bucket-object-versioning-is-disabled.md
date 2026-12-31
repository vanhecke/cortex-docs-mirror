# AWS Lightsail bucket Object Versioning is disabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_LIGHTSAIL_STORAGE_BUCKET
Clouds: AWS
FID: 60001532
FType: AWS Lightsail bucket Object Versioning is disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-lightsail-bucket-object-versioning-is-disabled

## Description

AWS Lightsail buckets lacking object versioning are susceptible to data loss and unauthorized modification. Disabling this feature removes the ability to revert to previous versions of objects after accidental deletion or malicious alteration. Lightsail buckets provide object storage, allowing data access from anywhere. Object versioning creates version history for every object stored. Without versioning, accidental deletion or malicious overwrites result in permanent data loss, severely impacting data integrity and potentially leading to business disruption or data breaches. Attackers could exploit this misconfiguration to permanently delete or modify critical data. To mitigate this risk, enable object versioning on all AWS Lightsail buckets, this ensures data recoverability, protecting against accidental or malicious actions and mitigating the risk of significant data loss. Regularly review bucket configurations to ensure object versioning remains active. Implement robust access control mechanisms.

## Remediation

Sign in to the Lightsail console https://lightsail.aws.amazon.com/ In the left navigation pane, choose 'Storage' Under 'Buckets', select the reported bucket Under the 'Versioning' section, toggle the versioning feature to enabled In the Enable Versioning pop-up, click on 'Yes,enable'.
