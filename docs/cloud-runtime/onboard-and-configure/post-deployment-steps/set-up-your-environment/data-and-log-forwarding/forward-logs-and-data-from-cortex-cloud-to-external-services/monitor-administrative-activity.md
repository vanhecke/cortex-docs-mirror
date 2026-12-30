# Monitor administrative activity

Path: Cortex Cloud Runtime Security > Onboard and Configure > Post-deployment steps > Set up your environment > Data and log forwarding > Forward logs and data from Cortex Cloud to external services > Monitor administrative activity
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/post-deployment-steps/set-up-your-environment/data-and-log-forwarding/forward-logs-and-data-from-cortex-cloud-to-external-services/monitor-administrative-activity
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/post-deployment-steps/set-up-your-environment/data-and-log-forwarding/forward-logs-and-data-from-cortex-cloud-to-external-services/monitor-administrative-activity
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/onboard-cortex-xdr/post-deployment-steps/set-up-your-environment/data-and-log-forwarding/forward-logs-and-data-from-cortex-xdr-to-external-services/monitor-administrative-activity
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/post-onboarding/set-up-your-environment/data-and-log-forwarding/forward-logs-and-data-from-cortex-cloud-to-external-services/monitor-administrative-activity
Applies to: Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-cloud-runtime, cortex-cloud
Summary: Monitor Cortex Cloud administrative and investigative activity with management audit logs and notifications.

From **Settings** → **Management Audit Logs**, you can track the status of all administrative and investigative actions. Cortex Cloud stores audit logs for 365 days (instead of 180 days, which was the retention period in the past). Use the page filters to narrow the results or manage tables to add or remove fields as needed.

To ensure you and your colleagues stay informed about administrative activity, you can configure notification forwarding to forward your Management Audit log to an email distribution list, Syslog server, or Slack channel.

The following table describes the default **and optional fields** that you can view in alphabetical order.

- Email: Email address of the administrative user
- Description: Descriptive summary of the administrative action. Hover over this field to view more detailed information in a popup tooltip. This enables you to know exactly what has changed, and, if necessary, roll back the change.
- Host Name: Name of any relevant affected hosts
- ID: Unique ID of the action
- Result: Result of the administrative action: Success, Partial, or Fail.
- Subtype: Subcategory of action
- Timestamp: Time and date of the action
- Type: Agent Configuration: Configuration of a particular Cortex XDR agent on a particular endpoint.
- Type: Agent Installation: Installation of the Cortex XDR agent on a particular endpoint.
- Type: Issue Exclusions: Suppression of particular issues from Cortex Cloud.
- Type: Issue Fields: Modification of issue fields.
- Type: Issue Layouts: Modification of issue layouts.
- Type: Issue Layout Rules: Modification of issue layout rules.
- Type: Issue Notifications: Modification of the format or timing of issues.
- Type: Issue Rules: Modification of issue rules.
- Type: API Key: Modification of the Cortex Cloud API key.
- Type: Authentication: User sessions started, along with the user name that started the session.
- Type: Broker API: Operation related to the Broker application programming interface (API).
- Type: Broker VM: Operation related to the Broker virtual machine (VM).
- Type: Dashboards: Use of particular dashboards.
- Type: Device Control Permanent Exceptions: Modification of permanent device control exceptions.
- Type: Device Control Profile: Modification of a device control profile.
- Type: Device Control Temporary Exceptions: Modification of temporary device control exceptions.
- Type: Disk Encryption Profile: Modification of a disk encryption profile.
- Type: Endpoint Administration: Management of endpoints.
- Type: Endpoint Groups: Management of endpoint groups.
- Type: Extensions Policy: Modification of extension policy settings, including host firewall and disk encryption.
- Type: Extensions Profiles: Modification of extension profile settings.
- Type: Global Exceptions: Management of global exceptions.
- Type: Host Firewall Profile: Modification of a host firewall profile.
- Type: Host Insights: Initiation of Host Insights data collection scan (Host Inventory and Vulnerability Assessment).
- Type: Case Management: Actions taken on cases and on the assets, issues, and artifacts in cases.
- Type: Ingest Data: Import of data for immediate use or storage in a database.
- Type: Integrations: Integration operations, such as integrating Slack for outbound notifications.
- Type: Licensing: Any licensing-related operation.
- Type: Live Terminal: Remote terminal sessions created and actions taken in the file manager or task manager, a complete history of commands issued, their success, and the response.
- Type: Managed Threat Hunting: Activity relating to managed threat hunting.
- Type: MSSP: Management of security services providers.
- Type: Policy &amp; Profiles: Activity related to managing policies and profiles.
- Type: Prevention Policy Rules: Modification of prevention policy rules.
- Type: Protection Policy: Modification of the protection policy.
- Type: Protection Profile: Modification of the protection profile.
- Type: Public API: Authentication activity using an associated Cortex Cloud API key.
- Type: Query Center: Operations in the Query Center.
- Type: Remediation: Remediation operations.
- Type: Reporting: Any reporting activity.
- Type: Response: Remedial actions taken. For example: Isolate a host, undo host isolation, add a file hash signature to the block list, or undo the addition to the block list.
- Type: Rules: Modification of rules.
- Type: Rules Exceptions: Creation, editing, or deletion under Rules exceptions.
- Type: SaaS Collection: Any collected SaaS data.
- Type: Script Execution: Any script execution.
- Type: Starred Cases: Modification of starred cases.
- Type: Vulnerability Assessment: Any vulnerability assessment activity.
- User Name: The user who performed the action.
