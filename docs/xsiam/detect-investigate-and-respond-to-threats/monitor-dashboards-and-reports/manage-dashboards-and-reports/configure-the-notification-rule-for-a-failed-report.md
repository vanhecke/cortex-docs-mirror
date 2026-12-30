# Configure the notification rule for a failed report

Path: Cortex XSIAM Documentation > Detect, Investigate, and respond to threats > Monitor dashboards and reports > Manage dashboards and reports > Configure the notification rule for a failed report
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/manage-dashboards-and-reports/configure-the-notification-rule-for-a-failed-report
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/dashboards-and-reports/monitor-dashboards-and-reports/manage-dashboards-and-reports/configure-the-notification-rule-for-a-failed-report
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/dashboards-and-reports/monitor-dashboards-and-reports/manage-dashboards-and-reports/configure-the-notification-rule-for-a-failed-report
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/manage-dashboards-and-reports/configure-the-notification-rule-for-a-failed-report
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/inventory-and-monitoring/dashboards-and-reports/manage-dashboards-and-reports/configure-the-notification-rule-for-a-failed-report
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/detect-investigate-and-respond-to-threats/monitor-dashboards-and-reports/manage-dashboards-and-reports/configure-the-notification-rule-for-a-failed-report
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security, Cortex AgentiX
Products: cortex-xsiam
Summary: Configure Cortex XSIAM notifications for failed report generation and delivery.

You can receive an email or send a notification to a syslog server if a report fails to run due to a timeout or fails to upload to the GCP bucket.

1. Under **Settings → Configurations → General → Notifications**, click **Add Forwarding Configuration**.
2. Enter a name and a description for your rule, and under **Log Type**, select **Management Audit Logs**.
3. Use a filter to select the **Type** as Reporting, **Subtype** as Run Report, and **Result** as Fail.
4. Enter a distribution list to receive notifications by email or select a syslog server.
5. Click **Next**.
6. Review settings and click **Create**.
