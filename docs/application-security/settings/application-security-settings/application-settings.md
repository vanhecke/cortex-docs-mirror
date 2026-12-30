# Application settings

Path: Cortex Cloud Application Security > Settings > Application Security settings > Application settings
Source: https://cortex-docs.paloaltonetworks.com/application-security/settings/application-security-settings/application-settings
Products: cortex-cloud, appsec
Summary: Set how applications track assets and how fast issues must be remediated.
Set how business applications track their assets and how fast issues must be remediated.

### Auto-refresh related app assets

When **Enabled**, Cortex Cloud refreshes each business application every four hours, adding and removing related repositories, pipelines, registries, and cloud accounts. When Disabled, an application stays as it was created and needs manual updates.

The setting saves when you select the toggle. No Save step is needed.

### Define the issue target SLA per issue severity

Each issue's SLA status is determined by these targets. Cortex Cloud applies updates automatically during periodic scans (every 12 hours).

1. Enter a number of days for Critical, High, Medium, and Low.
2. Select **Save** in this section.

Each value is required and must be between 0 and 1,000. The field shows one of these errors until the value is valid: Save stays disabled while any field is invalid.

Cortex Cloud records every change to an SLA target in the audit log, with the previous and new values.

### Approaching SLA Threshold

Set how many days before the SLA breach an issue is marked as Approaching SLA, so that teams can act before the issue becomes overdue.

* Enter a number of days in the days before overdue field > Save (in this section).

The value has the same 0 to 1,000 limits and errors as the SLA targets. A change is recorded in the audit log.

For information about SLA, see service-lead-agreements-sla.
