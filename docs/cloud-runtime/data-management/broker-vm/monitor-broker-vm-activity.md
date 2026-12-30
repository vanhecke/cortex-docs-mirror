# Monitor Broker VM activity

Path: Cortex Cloud Runtime Security > Data Management > Broker VM > Monitor Broker VM activity
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/data-management/broker-vm/monitor-broker-vm-activity
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/data-management/broker-vm/monitor-broker-vm-activity
Applies to: Cortex Cloud
Products: cortex-cloud-runtime, cortex-cloud
Summary: Monitor Broker VM activity and operational status.

Learn more about the monitored Cortex Cloud Broker VM activities.

Cortex Cloud logs entries for events related to the Broker VM monitored activities. Cortex Cloud stores the logs for 365 days. To view the Broker VM audit logs, select Settings → Management Audit Logs.

To ensure you and your colleagues stay informed about Broker VM activity, you can [Configure notification forwarding](../../onboard-and-configure/post-deployment-steps/set-up-your-environment/data-and-log-forwarding/forward-logs-and-data-from-cortex-cloud-to-external-services/configure-notification-forwarding.md) to forward your Broker VM audit logs to an email distribution list or Syslog server.

You can customize your view of the logs by adding or removing filters to the Management Audit Logs table. You can also filter the page result to narrow down your search. The following table describes the default and optional fields that you can view in the Cortex Cloud Management Audit Logs table:

#### Note

Certain fields are exposed and hidden by default. An asterisk (\*) is beside every field that is exposed by default.

- Description\*: Log message that describes the action.
- Email: Email of the user who performed the action.
- Host Name\*: Name of any relevant affected hosts.
- ID: Unique ID of the action.
- Reason: This field is not applicable for Broker VM logs.
- Result\*: The result of the action ( `Success`, `Fail`, or `N/A`)
- Severity\*: `Critical`
- Severity\*: `High`
- Severity\*: `Medium`
- Severity\*: `Low`
- Severity\*: `Informational`
- Timestamp\*: Date and time when the action occurred.
- Type\* and Sub-Type\*: Broker VMs:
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
- Type\* and Sub-Type\*: Action on device
- Type\* and Sub-Type\*: Add Cluster
- Type\* and Sub-Type\*: Applet Activated
- Type\* and Sub-Type\*: Applet Configuration
- Type\* and Sub-Type\*: Applet connection_test Action
- Type\* and Sub-Type\*: Applet Deactivated
- Type\* and Sub-Type\*: Applet License Expired
- Type\* and Sub-Type\*: Applet Mount Share Action
- Type\* and Sub-Type\*: Applet Mount Share Test Action
- Type\* and Sub-Type\*: Applet preview Action
- Type\* and Sub-Type\*: Applet Scan Now Action
- Type\* and Sub-Type\*: Applet Set Configuration
- Type\* and Sub-Type\*: Applet Unmount All Shares Action
- Type\* and Sub-Type\*: Applet Upgrade: Records manual or automatic updates of individual applets.
- Type\* and Sub-Type\*: Authentication succeeded
- Type\* and Sub-Type\*: Broker Log
- Type\* and Sub-Type\*: Cluster Configuration
- Type\* and Sub-Type\*: Cluster Failover
- Type\* and Sub-Type\*: Cluster health declined
- Type\* and Sub-Type\*: Cluster health recovered
- Type\* and Sub-Type\*: Cluster Switchover
- Type\* and Sub-Type\*: Device configuration
- Type\* and Sub-Type\*: Disconnect
- Type\* and Sub-Type\*: Register
- Type\* and Sub-Type\*: Remove Cluster
- Type\* and Sub-Type\*: Remove Device
- Type\* and Sub-Type\*: Rolling Upgrades
- Type\* and Sub-Type\*: Subscription Created
- Type\* and Sub-Type\*: Subscription Deleted
- Type\* and Sub-Type\*: Subscription Edited
- Type\* and Sub-Type\*: Broker API:
- Authentication failed
- Type\* and Sub-Type\*: Authentication failed
- User Name\*: Name of the user who performed the action.
