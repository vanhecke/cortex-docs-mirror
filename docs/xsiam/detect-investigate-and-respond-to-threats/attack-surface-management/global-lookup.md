# Global Lookup

Path: Cortex XSIAM Documentation > Detect, Investigate, and respond to threats > Attack surface management > Global Lookup
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/attack-surface-management/global-lookup
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/attack-surface-management/global-lookup
Applies to: Cortex XSIAM, Cortex XDR
Products: cortex-xsiam, attack-surface-management
Summary: Query and enrich global internet scan data for IP addresses, domains, and certificate hashes in Cortex XSIAM.

Global Lookup allows you to query global internet scan data for certificate hashes, IP addresses, and domains. This internet data is enriched with registration information, geolocation, related certificates, observed services, ASNs, and passive DNS records. Global Lookup is not limited to your own attack surface, offering clear insights into indicator ownership and accelerating the analysis of potentially malicious indicators.

Global Lookup enables you to:

* View and analyze up to 30 days of data, and select up to a 30-day range to search within the last 6 months.
* View the services that have been open on a given IP address over the last 6 months.
* Pivot to Global Lookup directly from IP addresses, domains, and certificates found in attack surface or vulnerability issues.

How to use Global Lookup

1. Navigate to **Modules** → **Attack Surface** → **Global Lookup**.
2. Enter an IP address, domain, or certificate hash (MD5, SHA1, and SHA256) in the Search box.
