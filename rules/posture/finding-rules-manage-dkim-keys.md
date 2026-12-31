# Manage DKIM Keys
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000197
FType: Manage DKIM Keys is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/manage-dkim-keys

## Description

Salesforce uses DKIM keys to sign outbound emails that your organization sends from the Salesforce platform. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From Setup, enter DKIM Keys in the Quick Find box, and then select DKIM Keys. Click Create New Key. The new DKIM key pair defaults to the Inactive state. Select the RSA key size. Consider email recipient limitations and industry-specific security regulations when choosing the key size. For Selector, enter a unique name to identify the key name. For Alternate Selector, enter a unique name. The alternate selector allows Salesforce to auto-rotate your keys. Enter the domain name used to send emails for your Salesforce org. The domain name used applies to the DKIM key. After you create a DKIM key and specify a domain name, you can’t edit the domain name. For domain match pattern, enter a comma-separated list of domain patterns that the domain name must match before Salesforce signs an email with this DKIM key. Example.com - DomainOnly: Sign if sending domain matches at the domain level only (example.com, but not mail.example.com). .example.com - SubdomainsOnly: Sign if sending domain matches at the subdomain level only (mail.example.com, but not example.com). example.com,*.example.com - DomainAndSubdomains: Sign if sending domain matches at the domain and subdomain levels (example.com and mail.example.com). Save your changes. Salesforce publishes your TXT records for this DKIM key to your domain’s DNS record. Before activating this key, add the CNAME and Alternate CNAME records from your DKIM Key Details page to your domain’s DNS record. When the DNS publication is complete, your CNAME and alternate CNAME records appear on the DKIM Key Details page. It can take time for DNS publication to finish around the world. On the DKIM Key Details page, click Deactivate.
