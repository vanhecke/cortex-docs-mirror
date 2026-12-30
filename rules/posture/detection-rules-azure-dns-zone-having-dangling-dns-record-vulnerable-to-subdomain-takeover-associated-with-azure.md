# Azure DNS Zone having dangling DNS Record vulnerable to subdomain takeover associated with Azure Storage account blob

ID: posture/detection-rules-azure-dns-zone-having-dangling-dns-record-vulnerable-to-subdomain-takeover-associated-with-azure
Severity: High
Type: Detection
MITRE: T1190 (T1190) (T1190)
Tactics: TA0001 (TA0001) (TA0001)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

Dangling DNS records in Azure DNS zones associated with deleted Azure Storage account blobs present a subdomain takeover risk. These records point to non-existent resources, creating an opportunity for attackers. Azure DNS zones manage domain name resolution, while Azure Storage accounts provide cloud storage. A misconfiguration occurs when a DNS record continues to point to a deleted blob within an Azure Storage account. Attackers can register a new blob with the same name, effectively taking control of the subdomain to host malicious content, enabling phishing or data breaches. The impact of this misconfiguration is the potential for subdomain takeover, leading to reputational damage, phishing attacks, and data breaches. Maintaining accurate DNS records is crucial for preventing unauthorized access and maintaining the integrity of your online presence. Properly managing DNS records ensures that only authorized resources are accessible via your domain. To mitigate this, regularly audit Azure DNS zones for dangling records. Delete or update any DNS records pointing to non-existent Azure Storage account blobs. Implement automated checks and alerts for deleted storage resources to proactively identify and address potential misconfigurations.

## Response

Manual steps: Azure DNS Recordsets - Manual remediation steps: Log in to the Azure Portal and search for 'DNS zones' Select 'DNS zones' from the search results Select the DNS zone associated with the reported DNS record On the left-hand menu, under 'DNS Management,' select 'Recordsets' Locate and select the reported DNS record Update or remove the DNS Record if no longer necessary
