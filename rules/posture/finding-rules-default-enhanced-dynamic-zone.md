# Default Enhanced Dynamic Zone

ID: posture/finding-rules-default-enhanced-dynamic-zone
Severity: Low
Type: Finding
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

The Default Enhanced Dynamic Zone is in an inactive state by default; activate it to block all anonymizing proxies. Recommended Value: Should be equal to [ ACTIVE ]

## Response

Remediation Instructions: In the Admin Console, go to Security Networks. Select "Add zoneEnhanced Dynamic Zone". The Add Enhanced Dynamic Zone dialog opens. Enter a zone name. Select "Block" access from IPs matching conditions if you want to block the IP service category, locations, and ASNs in the zone. Select an IP service category option. Not configured: No IP service categories are configured for the specified zone. Include the following IP service categories: the IP service categories selected in the next step are included in the zone. All IP service categories, except for those selected in the next step, are excluded from the zone; all other IP service categories are included. In the "Type an IP service category name" field, enter the IP service categories for the zone. Select a location option. The locations selected in the next step are included within the zone. All locations except those selected in the next step are excluded from the zone, while all other locations are included. In the location field, enter the country and state or region, if applicable. Click "Add Another" to add more locations. In the ISP's autonomous system number (ASN) field, enter the ASN(s) you want to include in the zone. Click Save.
