# Reference C: Limitations

Path: Cortex Cloud Application Security > Application Security Posture Management (ASPM) > Manage the third-party data lifecycle > Manage dynamic application testing (DAST) issues > References > Reference C: Limitations
Source: https://cortex-docs.paloaltonetworks.com/application-security/application-security-posture-management-aspm/manage-the-third-party-data-lifecycle/manage-dynamic-application-testing-dast-issues/references/reference-c-limitations
Products: cortex-cloud, appsec
Summary: Limitations of the Bright DAST integration.
The following limitations apply to the Bright dynamic application security testing (DAST) integration:

* **Bright cloud only**. The setup wizard connects only to the Bright cloud service at app.brightsec.com
* **Bright is the only DAST source**. No other DAST vendor is supported, and the Generic 3rd Party AppSec Collector rejects DAST results
* **Open results only**. Results that Bright marks as fixed or ignored are not ingested
* **Token is fixed at creation**. The API token cannot be edited on an existing integration
* **One token per integration**. A Bright token cannot be shared across integrations
* **Latest scan wins**. Findings reflect the latest Bright scan of each project. A finding absent from a new scan is removed, whether or not the weakness was fixed
* **No DAST coverage view**. The AppSec Coverage page has no DAST scanner type
* **Periodic evaluation only**. DAST policies run on periodic scans and create issues. They do not block
* **Scan execution stays in Bright**. Cortex Cloud does not start, schedule, or configure Bright scans
* **10,000 entry points per project**. Cortex Cloud reads at most 10,000 entry points from each Bright project. Entry points beyond the limit are not added to the generated specification or to the inventory as API endpoint assets. Findings on those entry points are still ingested, without an endpoint asset
