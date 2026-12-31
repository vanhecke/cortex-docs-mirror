# GCP Cloud DNS zones using RSASHA1 algorithm for DNSSEC zone-signing
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_DNS_MANAGED_ZONE
Clouds: GCP
FID: 60000156
FType: GCP Cloud DNS zones using RSASHA1 algorithm for DNSSEC zone-signing
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-cloud-dns-zones-using-rsasha1-algorithm-for-dnssec-zone-signing

## Description

GCP Cloud DNS zones employing the RSASHA1 algorithm for DNSSEC are vulnerable to cryptographic attacks. This misconfiguration weakens DNSSEC's ability to protect against DNS spoofing and cache poisoning. The Cloud DNS service allows for configuring DNSSEC using various algorithms. RSASHA1 is considered cryptographically weak and vulnerable to attacks due to its smaller key size and known vulnerabilities. Attackers could exploit this weakness to manipulate DNS records, redirecting users to malicious websites or intercepting sensitive data. Successful exploitation could lead to DNS spoofing, phishing attacks, and data breaches. Using stronger algorithms like RSASHA256 or RSASHA512 is crucial to ensure DNSSEC's effectiveness in protecting against these threats. These algorithms offer superior cryptographic strength and resistance to known attacks. To remediate, immediately update all affected GCP Cloud DNS zones to utilize a more secure algorithm like RSASHA256 or RSASHA512. Regularly review and update DNSSEC algorithms to maintain the highest level of security. Implement monitoring to detect and alert on any future use of weak algorithms.

## Remediation

Manual steps: Google Cloud DNS Managed Zone - Manual remediation steps: Currently, DNSSEC zone-signing can be updated using command line interface only. If you need to change the settings for a managed zone where it has been enabled, you have to turn DNSSEC off and then re-enable it with different settings. To turn off DNSSEC, run following command: gcloud dns managed-zones update <ZONE_NAME> --dnssec-state off To update zone-signing for a reported managed DNS Zone, run following command: gcloud dns managed-zones update <ZONE_NAME> --dnssec-state on --ksk-algorithm <KSK_ALGORITHM> --ksk-key-length <KSK_KEY_LENGTH> --zsk-algorithm <ZSK_ALGORITHM> --zsk-key-length <ZSK_KEY_LENGTH> --denial-of-existence <DENIAL_OF_EXISTENCE>
