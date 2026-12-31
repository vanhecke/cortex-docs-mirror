# Monitor Broker VM activity
> Monitor Broker VM activity in Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
Topics: data-ingestion
src: cortex-xsiam/configure-cortex-xsiam/data-management/broker-vm/monitor-broker-vm-activity, cortex-xdr/configure-cortex-xdr/data-management/broker-vm/monitor-broker-vm-activity, cortex-cloud-posture-management/data-management/broker-vm/monitor-broker-vm-activity, cortex-cloud-runtime-security/data-management/broker-vm/monitor-broker-vm-activity, data-security-documentation/data-management/broker-vm/monitor-broker-vm-activity

Learn more about the monitored Cortex Broker VM activities.

Cortex logs entries for events related to the Broker VM monitored activities. Cortex stores the logs for 365 days. To view the Broker VM audit logs, select Settings → Management Audit Logs.

To ensure you and your colleagues stay informed about Broker VM activity, you can [Configure notification forwarding](../../../onboard-cortex-xsiam/post-deployment/data-and-log-forwarding/forward-logs-and-data-from-cortex-xsiam-to-external-services/configure-notification-forwarding.md) to forward your Broker VM audit logs to an email distribution list or Syslog server.

You can customize your view of the logs by adding or removing filters to the Management Audit Logs table. You can also filter the page result to narrow down your search. The following table describes the default and optional fields that you can view in the Cortex Management Audit Logs table:

[only XSIAM]

**Note:**
Certain fields are exposed and hidden by default. An asterisk (\*) is beside every field that is exposed by default.

[/only]

[only XDR CLOUD-PM CLOUD-RT DSPM]

#### Note

Certain fields are exposed and hidden by default. An asterisk (\*) is beside every field that is exposed by default.

[/only]

| Field | Description |
|---|---|
| Description\* | Log message that describes the action. |
| Email | Email of the user who performed the action. |
| Host Name\* | Name of any relevant affected hosts. |
| ID | Unique ID of the action. |
| Reason | This field is not applicable for Broker VM logs. |
| Result\* | The result of the action ( `Success`, `Fail`, or `N/A`) |
| Severity\* | Severity associated with the log:

- `Critical`

- `High`

- `Medium`

- `Low`

- `Informational`

|
| Timestamp\* | Date and time when the action occurred. |
| Type\* and Sub-Type\* | Additional classifications of Broker VM logs (Type and Sub-Type):

- Broker VMs:

- Action on device

- Add Cluster

- Applet Activated

- Applet Configuration

- Applet connection_test Action

- Applet Deactivated

- Applet License Expired

- Applet Mount Share Action

- Applet Mount Share Test Action

- Applet preview Action

- Applet Scan Now Action

- Applet Set Configuration

- Applet Unmount All Shares Action

- Applet Upgrade: Records manual or automatic updates of individual applets.

- Authentication succeeded

- Broker Log

- Cluster Configuration

- Cluster Failover

- Cluster health declined

- Cluster health recovered

- Cluster Switchover

- Device configuration

- Disconnect

- Register

- Remove Cluster

- Remove Device

- Rolling Upgrades

- Subscription Created

- Subscription Deleted

- Subscription Edited

- Broker API:

- Authentication failed

|
| User Name\* | Name of the user who performed the action. |
