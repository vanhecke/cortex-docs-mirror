# GCP Memorystore for Redis instance has AUTH disabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_MEMORYSTORE_INSTANCE
Clouds: GCP
FID: 60001526
FType: GCP Memorystore for Redis instance has AUTH disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-memorystore-for-redis-instance-has-auth-disabled

## Description

GCP Memorystore for Redis instances with 'AUTH' disabled are exposed to unauthorized access, allowing any network-reachable client to connect and manipulate data without credentials, posing a significant data integrity and confidentiality misconfiguration. GCP Memorystore for Redis is a crucial in-memory data store. When the 'AUTH' setting is disabled, it removes the essential authentication layer, allowing any client with network access to the instance to connect and execute commands without providing any credentials. This misconfiguration creates a direct pathway for attackers to compromise the Redis database, potentially leading to data manipulation, exfiltration, or a denial of service. The impact of this misconfiguration can be severe, ranging from complete data compromise and unauthorized operations to service disruption and compliance violations. Ensuring 'AUTH' is enabled is critical for safeguarding the integrity and confidentiality of sensitive data stored within the Redis instance, as it mandates proper authentication before any operations can be performed, enforcing a fundamental security control. To mitigate this misconfiguration, it is imperative to enable the 'AUTH' setting for all GCP Memorystore for Redis instances. This involves configuring a strong, unique password that clients must provide to establish a connection. Regularly rotate these passwords and ensure network access to the Redis instance is strictly controlled and limited to authorized services and applications only.

## Remediation

Manual steps: Google Cloud Memorystore Instance - Manual remediation steps: Sign in to the Google Cloud Management Console. Navigate to the 'Memorystore for Redis' page Under 'Instances', click on the reported instance. Select 'EDIT' on the top navigation bar Under 'Edit Redis instance' page, under 'Security', select the 'Enable AUTH' checkbox Click on 'SAVE'.
