# Monitor agent activity

Path: Cortex XDR Documentation > Protect your endpoints > Install and manage endpoints > Manage endpoint protection > Monitor agent activity
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/protect-your-endpoints/install-and-manage-endpoints/manage-endpoint-protection/monitor-agent-activity
Products: cortex-xdr
> **Note:** ### Note
>
> **Note:** Viewing agent audit logs requires either a Cortex XDR Prevent or Cortex XDR Pro per Endpoint license.

The Cortex XDR agent logs entries for events that are monitored by the Cortex XDR agent, and hourly reports the logs back to Cortex XDR. Cortex XDR stores the logs for 365 days. To view the XDR agent logs, select **Settings** → **Agent Auditing**.

To ensure you and your colleagues stay informed about agent activity, you can [Configure Notification Forwarding](../../../onboard-cortex-xdr/post-deployment-steps/set-up-your-environment/data-and-log-forwarding/forward-logs-and-data-from-cortex-xdr-to-external-services/configure-notification-forwarding.md) to forward your Agent Audit log to an email distribution list, Syslog server, or Slack channel.

You can customize your view of the logs by adding or removing filters to the **Agent Audits Table**. You can also filter the page result to narrow down your search. The following table describes the default and optional fields that you can view in the Cortex XDR **Agents Audit Table**:

- Category: **Audit**: Successful changes to the agent indicating correct behavior.
- Category: **Monitoring**: Unsuccessful changes to the agent that may require administrator intervention.
- Category: **Status**: Indication of the agent status.
- Description: Log message that describes the action.
- Domain: Domain to which the endpoint belongs.
- Endpoint ID: A unique ID assigned by the XDR agent.
- Endpoint Name: Endpoint hostname.
- Received Time: Date and time when the action was received by the agent and reported back to Cortex XDR.
- Result: The result of the action (Success, Fail, or N/A)
- Severity: Critical
- Severity: High
- Severity: Medium
- Severity: Low
- Severity: Informational
- Type and Sub-Type: Installation:
- Install
- Uninstall
- Upgrade
- Type and Sub-Type: Install
- Type and Sub-Type: Uninstall
- Type and Sub-Type: Upgrade
- Type and Sub-Type: Policy change:
- Local Configuration Change
- Content Update
- Policy Update
- Process Exception
- Hash Exception
- Type and Sub-Type: Local Configuration Change
- Type and Sub-Type: Content Update
- Type and Sub-Type: Policy Update
- Type and Sub-Type: Process Exception
- Type and Sub-Type: Hash Exception
- Type and Sub-Type: Agent service:
- Service start (reported only when the agent fails to start and the **RESULT** is `Fail`)
- Service stopped
- Anti-Tampering (reported when anti-tamper protection is disabled locally on an agent)
- Type and Sub-Type: Service start (reported only when the agent fails to start and the **RESULT** is `Fail`)
- Type and Sub-Type: Service stopped
- Type and Sub-Type: Anti-Tampering (reported when anti-tamper protection is disabled locally on an agent)
- Type and Sub-Type: Agent modules:
- Module initialization
- Local analysis module
- Local analysis feature extraction
- Type and Sub-Type: Module initialization
- Type and Sub-Type: Local analysis module
- Type and Sub-Type: Local analysis feature extraction
- Type and Sub-Type: Agent status:
- Fully protected
- OS incompatible
- Software incompatible
- Kernel driver initialization
- Kernel extension initialization
- Proxy communication
- Quota exceeded (reported when old prevention data is being deleted from the endpoint)
- Minimal content
- Type and Sub-Type: Fully protected
- Type and Sub-Type: OS incompatible
- Type and Sub-Type: Software incompatible
- Type and Sub-Type: Kernel driver initialization
- Type and Sub-Type: Kernel extension initialization
- Type and Sub-Type: Proxy communication
- Type and Sub-Type: Quota exceeded (reported when old prevention data is being deleted from the endpoint)
- Type and Sub-Type: Minimal content
- Type and Sub-Type: Action:
- Endpoint Token
- Scan
- File retrieval
- Terminate process
- Isolate
- Cancel isolation
- Payload execution
- Quarantine
- Restore
- Block IP address
- Unblock IP address
- Tagging
- Type and Sub-Type: Endpoint Token
- Type and Sub-Type: Scan
- Type and Sub-Type: File retrieval
- Type and Sub-Type: Terminate process
- Type and Sub-Type: Isolate
- Type and Sub-Type: Cancel isolation
- Type and Sub-Type: Payload execution
- Type and Sub-Type: Quarantine
- Type and Sub-Type: Restore
- Type and Sub-Type: Block IP address
- Type and Sub-Type: Unblock IP address
- Type and Sub-Type: Tagging
- Timestamp: Date and time when the action occurred.
- XDR Agent Version: The version of the XDR agent running on the endpoint.
