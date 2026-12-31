# AWS Route53 Domain transfer lock is not enabled
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: ROUTE53_DOMAIN
Clouds: AWS
FID: 60001482
FType: AWS Route53 Domain transfer lock is not enabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-route53-domain-transfer-lock-is-not-enabled

## Description

Unauthorized transfer of AWS Route53 domains poses a significant security risk, potentially leading to service disruptions and data breaches. Route53's domain transfer lock mechanism, controlled by the 'clientTransferProhibited' flag, prevents unauthorized domain transfers. Disabling this setting removes this crucial protection, making the domain vulnerable to malicious actors who could seize control, redirect traffic, or compromise associated services. This could result in significant financial losses and reputational damage. A successful unauthorized transfer could disrupt services, leading to data loss or exposure. Enabling the transfer lock is a critical security best practice to protect against such attacks. Maintaining control of your domain is essential for business continuity and data security. To mitigate this risk, ensure the 'clientTransferProhibited' flag is enabled for all Route53 domains. Regularly audit your Route53 configuration to verify the lock status and immediately remediate any instances where it's disabled. Implement strong access controls to prevent unintended modifications to domain settings.

## Remediation

To lock a domain to prevent unauthorized transfer to another registrar, perform the following actions: Sign in to the AWS Management Console and open the Route 53 console at https://console.aws.amazon.com/route53/. In the navigation pane, choose 'Registered Domains'. Choose the name of the domain that is reported. On the 'Details' section, in the 'Actions' dropdown, choose 'Turn on transfer lock' to turn the transfer lock on. You can navigate to the 'Requests' page to see the progress of your request.
