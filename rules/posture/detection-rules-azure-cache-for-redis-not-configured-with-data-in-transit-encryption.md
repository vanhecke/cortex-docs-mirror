# Azure Cache for Redis not configured with data in transit encryption
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_REDIS_CACHE
Clouds: AZURE
FID: 60000823
FType: Azure Cache for Redis not configured with data in transit encryption
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-cache-for-redis-not-configured-with-data-in-transit-encryption

## Description

Azure Cache for Redis instances lacking data in transit encryption are vulnerable to eavesdropping attacks. Sensitive data transmitted between clients and cache servers can be intercepted and read by unauthorized actors if encryption is not enabled. Azure Cache for Redis offers the ability to encrypt data in transit using SSL/TLS. Disabling this setting exposes the cache to man-in-the-middle attacks and other network-based threats. Attackers could gain access to sensitive data stored in the cache, leading to data breaches and potential compliance violations. A successful attack could result in unauthorized access to sensitive application data stored within the Azure Cache for Redis instance. This compromise could lead to data exfiltration, service disruption, and reputational damage. Data in transit encryption is a critical security control to protect sensitive information. To mitigate this risk, ensure that all Azure Cache for Redis instances are configured with SSL connection enabled and clients connect using the secure port. Regularly review and update security settings to maintain a secure environment.

## Remediation

Manual steps: Azure Redis Cache - Manual remediation steps: To configure data in-transit for your existing Azure Cache for Redis follow below URL: https://learn.microsoft.com/en-us/azure/azure-cache-for-redis/cache-configure#access-ports
