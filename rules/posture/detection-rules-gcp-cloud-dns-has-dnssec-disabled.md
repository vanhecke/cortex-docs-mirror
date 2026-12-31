# GCP Cloud DNS has DNSSEC disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_DNS_MANAGED_ZONE
Clouds: GCP
FID: 60000125
FType: GCP Cloud DNS has DNSSEC disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-cloud-dns-has-dnssec-disabled

## Description

GCP Cloud DNS instances lacking DNSSEC enablement are vulnerable to DNS hijacking and man-in-the-middle attacks. Cloud DNS, a service offering DNS management, allows users to configure DNSSEC for added security. Disabling DNSSEC leaves DNS records unsigned, making them susceptible to manipulation by malicious actors. Attackers can inject false DNS records, redirecting users to phishing or malware sites, potentially leading to data breaches or credential theft. Without DNSSEC, compromised DNS records can cause significant damage, including brand reputation loss, financial losses from fraudulent transactions, and loss of user trust. Implementing DNSSEC adds a layer of cryptographic validation, ensuring authenticity and integrity of DNS responses, thus mitigating the risk of DNS-based attacks. To mitigate this risk, enable DNSSEC on all GCP Cloud DNS instances. Regularly review and update DNSSEC configurations, ensuring appropriate key management practices are followed. Employ robust monitoring to detect any unauthorized changes or anomalies in DNS records.

## Remediation

Manual steps: Google Cloud DNS Managed Zone - Manual remediation steps: Login to GCP portal Go to Network services Choose Cloud DNS Click on reported Cloud DNS / Zone name Under 'DNSSEC' column choose 'On' from the drop-down
