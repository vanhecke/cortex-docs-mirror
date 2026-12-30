# Additional setup for Active Directory Certificate Services (ADCS) events

Path: Cortex XSIAM Documentation > Reference and developer docs > Reference > Microsoft Windows security auditing setup > Enable security auditing event IDs > Additional setup for Active Directory Certificate Services (ADCS) events
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/reference-and-developer-docs/reference/microsoft-windows-security-auditing-setup/enable-security-auditing-event-ids/additional-setup-for-active-directory-certificate-services-adcs-events
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/reference-and-developer-docs/microsoft-windows-security-auditing-setup/enable-security-auditing-event-ids/additional-setup-for-active-directory-certificate-services-adcs-events
Applies to: Cortex XSIAM, Cortex XDR
Products: cortex-xsiam
Summary: Configure Active Directory Certificate Services (ADCS) auditing events for Cortex XSIAM data collection.

ADCS events with IDs 4880, 4881, 4886, 4887, 4896, 4898, 4899, 4900 require additional setup.

> **Note:** ### Note
>
> **Note:** Enabling auditing for Active Directory Certificate Services (ADCS) restarts (events 4880 and 4881) can significantly slow down the service if you have a large database. To prevent delays:
>
> **Note:** * Clean up the database: Remove any unnecessary entries to reduce its size.
> * Skip this audit: If restart speed is critical, consider not enabling auditing for ADCS starts and stops (event IDs 4880 and 4881).
