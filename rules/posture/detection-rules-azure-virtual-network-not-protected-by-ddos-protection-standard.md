# Azure Virtual network not protected by DDoS Protection Standard
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_VIRTUAL_NETWORK
Clouds: AZURE
FID: 60000704
FType: Azure Virtual network not protected by DDoS Protection Standard
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-virtual-network-not-protected-by-ddos-protection-standard

## Description

Azure Virtual Networks lacking DDoS Protection Standard are susceptible to distributed denial-of-service (DDoS) attacks. These attacks overwhelm network resources, causing service outages and impacting legitimate users' access. Unprotected Virtual Networks are significantly more vulnerable to such attacks. Azure DDoS Protection Standard offers advanced mitigation capabilities beyond basic protection. Without it, a successful DDoS attack could exhaust the Virtual Network's bandwidth and computational resources, leading to complete service unavailability. This exposes the network to data breaches and other compromises. The impact of this misconfiguration includes significant service disruption, potential data loss, and reputational damage. Implementing DDoS Protection Standard is crucial for ensuring business continuity and protecting against costly outages. Robust DDoS protection is a fundamental security best practice for all Virtual Networks. To mitigate this risk, ensure all Azure Virtual Networks are protected by DDoS Protection Standard. Regularly review and update the configuration of DDoS Protection to adapt to evolving threat landscapes. Consider implementing additional network security measures alongside DDoS Protection for a layered security approach.

## Remediation

Manual steps: Azure Virtual Network - Manual remediation steps: Log in to Azure Portal Go to Virtual networks dashboard Click on the reported Virtual network Under the 'Settings', click on 'DDoS protection' NOTE: Before enabling DDoS Protection, If already no DDoS protection plan exist you need to configure one DDoS protection plan for your organization by following below URL instructions: https://docs.microsoft.com/en-us/azure/ddos-protection/manage-ddos-protection#create-a-ddos-protection-plan Select 'Enable' for 'DDoS Protection Standard' and choose 'DDoS protection plan' from dropdown or enter DDoS protection plan resource ID. Click on 'Save'
