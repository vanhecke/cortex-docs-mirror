# GCP Cloud DNS zones using RSASHA1 algorithm for DNSSEC key-signing
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_DNS_MANAGED_ZONE
Clouds: GCP
FID: 60000155
FType: GCP Cloud DNS zones using RSASHA1 algorithm for DNSSEC key-signing
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-cloud-dns-zones-using-rsasha1-algorithm-for-dnssec-key-signing

## Description

GCP Cloud DNS zones employing the RSASHA1 algorithm for DNSSEC key signing present a significant security risk. The RSASHA1 algorithm is cryptographically weak and vulnerable to attacks, undermining the integrity and authenticity of DNS responses. Cloud DNS zones utilize DNSSEC to digitally sign DNS records, ensuring data integrity and authenticity. Using RSASHA1 weakens this security, allowing attackers to potentially forge DNS responses, redirecting traffic to malicious servers or disrupting service. This could lead to data breaches, phishing attacks, and denial-of-service conditions. Exploiting this misconfiguration can result in domain hijacking, leading to significant reputational damage and financial losses. Employing strong cryptographic algorithms for DNSSEC is crucial for maintaining the security and trust of a DNS zone. Robust DNSSEC configuration is a fundamental security best practice. To mitigate this risk, immediately update all Cloud DNS zones using RSASHA1 to a stronger algorithm such as RSASHA256 or RSASHA512. Regularly review and update DNSSEC key signing algorithms to ensure they align with current security best practices and are resistant to known attacks. Implement monitoring to detect and alert on any future use of weak algorithms.

## Remediation

Currently, DNSSEC key-signing can be updated using command line interface only. If you need to change the settings for a managed zone where it has been enabled, you have to turn DNSSEC off and then re-enable it with different settings. To turn off DNSSEC, run following command: gcloud dns managed-zones update <ZONE_NAME> --dnssec-state off To update key-signing for a reported managed DNS Zone, run following command: gcloud dns managed-zones update <ZONE_NAME> --dnssec-state on --ksk-algorithm <KSK_ALGORITHM> --ksk-key-length <KSK_KEY_LENGTH> --zsk-algorithm <ZSK_ALGORITHM> --zsk-key-length <ZSK_KEY_LENGTH> --denial-of-existence <DENIAL_OF_EXISTENCE>
