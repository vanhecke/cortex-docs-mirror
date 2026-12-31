# Manage dynamic application testing (DAST) issues
> Ingest Bright DAST findings and classify them by CWE and OWASP Top 10 category.
Applies to: APPSEC
src: application-security/application-security-posture-management-aspm/manage-the-third-party-data-lifecycle/manage-dynamic-application-testing-dast-issues

Dynamic application security testing (DAST) attacks a running web application, including the APIs it exposes, and reports the weaknesses that the application's responses prove, such as SQL injection or cross-site scripting. When Bright reports a CWE for a finding, Cortex Cloud classifies the finding by CWE and by OWASP Top 10 category.

Cortex Cloud ingests DAST findings from **Bright Security** (Bright). Each finding is attached to the business application that its Bright project is mapped to. Cortex Cloud also creates API endpoint assets and an API specification from the entry points of each Bright project; see [reference-d-api-endpoint-inventory-built-from-bright-data](manage-dynamic-application-testing-dast-issues/references/reference-d-api-endpoint-inventory-built-from-bright-data.md).

**Scope**: This guide covers connecting Bright, mapping Bright projects to business applications, creating policies for DAST findings, and investigating, prioritizing, and remediating DAST issues. Running scans, configuring scan targets, and choosing which tests Bright performs all happen in Bright, and are not covered here.

**Limitations**: Before setting up the integration, review the system constraints detailed in [reference-c-limitations](manage-dynamic-application-testing-dast-issues/references/reference-c-limitations.md).

### Connect Bright Security

For **prerequisites** and **connection** steps, see [bright-security](../../application-security/onboard-data-sources/ingest-third-party-data-sources/bright-security.md).

### Core achievements

* **Policy decides what enters the backlog**. An AppSec Policy turns only the DAST findings that match its conditions into DAST issues, and can override the issue severity. Findings that no policy matches do not create an issue
* **Urgency ranks issues by context, not severity alone**. Each DAST issue gets an Urgency level from the business criticality of its application, whether the affected assets are deployed and exposed, and whether its CWE is in the CWE Top 25 or OWASP Top 10
* **Every issue has an owner and a deadline**. You assign DAST issues, change their resolution status, and escalate them to a Case, as with other AppSec issues. A DAST issue carries an SLA when an SLA is defined
* **One backlog per application**. DAST issues appear beside the code, secrets, and supply chain issues of the same business application, so the application owner reviews all of them in one place

For how Cortex Cloud processes Bright results, see [reference-a-how-cortex-cloud-processes-bright-results](manage-dynamic-application-testing-dast-issues/references/reference-a-how-cortex-cloud-processes-bright-results.md) and [reference-b-which-bright-results-cortex-cloud-ingests](manage-dynamic-application-testing-dast-issues/references/reference-b-which-bright-results-cortex-cloud-ingests.md).

### Next steps

* [Onboard Bright Security](../../application-security/onboard-data-sources/ingest-third-party-data-sources/bright-security.md)
* [understand-the-dast-issues-and-findings-tables](manage-dynamic-application-testing-dast-issues/understand-the-dast-issues-and-findings-tables.md)
* [investigate-prioritize-and-remediate-dast-issues](manage-dynamic-application-testing-dast-issues/investigate-prioritize-and-remediate-dast-issues.md)
* [create-a-policy-for-dast-findings](manage-dynamic-application-testing-dast-issues/create-a-policy-for-dast-findings.md)
* [troubleshooting](manage-dynamic-application-testing-dast-issues/troubleshooting.md)
* [reference-a-how-cortex-cloud-processes-bright-results](manage-dynamic-application-testing-dast-issues/references/reference-a-how-cortex-cloud-processes-bright-results.md)
* [reference-b-which-bright-results-cortex-cloud-ingests](manage-dynamic-application-testing-dast-issues/references/reference-b-which-bright-results-cortex-cloud-ingests.md)
* [reference-c-limitations](manage-dynamic-application-testing-dast-issues/references/reference-c-limitations.md)
* [reference-d-api-endpoint-inventory-built-from-bright-data](manage-dynamic-application-testing-dast-issues/references/reference-d-api-endpoint-inventory-built-from-bright-data.md)
