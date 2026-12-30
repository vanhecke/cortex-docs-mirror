# Azure DNS Zone having dangling DNS Record vulnerable to subdomain takeover associated with Web App Service

ID: posture/detection-rules-azure-dns-zone-having-dangling-dns-record-vulnerable-to-subdomain-takeover-associated-with-web
Severity: High
Type: Detection
MITRE: T1190 (T1190) (T1190)
Tactics: TA0001 (TA0001) (TA0001)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Dangling DNS records in Azure DNS zones associated with deleted Azure Web App Services pose a significant subdomain takeover risk. These records point to non-existent resources, leaving subdomains vulnerable to malicious registration by attackers. Azure DNS zones manage domain name resolution for Azure resources, including Web App Services. Improper management of DNS records, specifically failing to remove records for deleted Web App Services, creates a misconfiguration. Attackers can exploit this by registering a new Web App Service with the same name, redirecting traffic to malicious content and potentially compromising user credentials or data. The impact of this misconfiguration includes phishing attacks, data breaches, brand damage, and disruption of services. Maintaining accurate DNS records ensures proper domain name resolution and prevents unauthorized resource registration. Deleting dangling DNS records eliminates the possibility of subdomain takeover. To mitigate this risk, regularly audit Azure DNS zones for records pointing to non-existent Web App Services. Promptly delete or update any dangling records. Implement automated processes to detect and remediate these misconfigurations. Regularly review and update your DNS records to reflect the current state of your Azure resources.

## Response

Manual steps: Azure DNS Recordsets - Manual remediation steps: Log in to the Azure Portal and search for 'DNS zones' Select 'DNS zones' from the search results Select the DNS zone associated with the reported DNS record On the left-hand menu, under 'DNS Management,' select 'Recordsets' Locate and select the reported DNS record Update or remove the DNS Record if no longer necessary
