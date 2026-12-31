# Configure notification forwarding
> Configure Cortex forwarding notifications for issues, cases, and audit logs with scoped filters, formats, grouping, and external destinations.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
Topics: data-retention
Other versions: AGENTIX `../../../../onboard-cortex-agentix/post-deployment-steps/log-forwarding/forward-logs-and-data-from-cortex-agentix-to-external-services/configure-notification-forwarding.md`
src: cortex-xsiam/onboard-cortex-xsiam/post-deployment/data-and-log-forwarding/forward-logs-and-data-from-cortex-xsiam-to-external-services/configure-notification-forwarding, cortex-xdr/onboard-cortex-xdr/post-deployment-steps/set-up-your-environment/data-and-log-forwarding/forward-logs-and-data-from-cortex-xdr-to-external-services/configure-notification-forwarding, cortex-cloud-posture-management/onboard-and-configure/post-deployment-steps/set-up-your-environment/data-and-log-forwarding/forward-logs-and-data-from-cortex-cloud-to-external-services/configure-notification-forwarding, cortex-cloud-runtime-security/onboard-and-configure/post-deployment-steps/set-up-your-environment/data-and-log-forwarding/forward-logs-and-data-from-cortex-cloud-to-external-services/configure-notification-forwarding, data-security-documentation/onboard-and-configure/post-onboarding/set-up-your-environment/data-and-log-forwarding/forward-logs-and-data-from-cortex-cloud-to-external-services/configure-notification-forwarding

[only XSIAM CLOUD-PM DSPM]

After you integrate with an external service such as Slack, a syslog server, Amazon S3, Amazon SQS, AWS Security Hub, Webhook, or Splunk, create a forwarding configuration that specifies the data or log type you want to forward. You can configure notifications for issues, cases, and logs. To send reports to email or Slack, see Run or schedule reports.

[/only]

[only XDR CLOUD-RT]

After you integrate with an external service such as Slack, a syslog server, Amazon S3, Amazon SQS, AWS Security Hub, Webhook, or Splunk, create a forwarding configuration that specifies the data or log type you want to forward. You can configure notifications for issues, cases, and logs. To send reports to email or Slack, see [Run or schedule reports](../../../../onboard-cortex-xdr/post-deployment-steps/dashboards-and-reports.md).

[/only]

**Warning:**
### Prerequisite

Before you can select an external service for notification forwarding, you must integrate the external service with Cortex. For more information, see [Configure external applications for forwarding](configure-external-applications-for-forwarding.md). No prior configuration is required to send data to an email distribution list.

How to configure notifications

1. Select Settings → **Configurations** → **General** → **Notifications** → **Add Forwarding Configuration**.
2. Enter a name for the configuration.
3.  Select the data or log type you want to forward:

    *   **Issues:** Send notifications for specific issue types.

### Note

[only XSIAM XDR CLOUD-PM CLOUD-RT]

- **Forwarding destinations**: Only issues and cases can be forwarded to Slack, Splunk, Amazon SQS, Amazon S3, or Webhook. Only issues can be forwarded to AWS Security Hub.

[/only]

[only DSPM]

- **Forwarding destinations**: Only issues and cases can be forwarded to Slack, Splunk, Amazon SQS, Amazon S3, or Webhook.

[/only]

- **Notification forwarding by domain**: To configure notification forwarding for issues by domain, select **Issues** and filter the Issues table by **Issue Domain**.

[only XSIAM]

- **Alert vs. issue format**: By default, new configurations use the issue format, but you can select the alert format if needed when forwarding to email, Slack, or a syslog server. You cannot forward issues in the alert format to Splunk, Amazon SQS, Amazon S3, AWS Security Hub, or Webhook.
Existing legacy configurations are not automatically updated and continue to send notifications in the alert format. To use the issue format, edit the existing configuration.

    * **Agent Audit Logs:** Send notifications for audit logs reported by your Cortex XDR agents.
    * **Management Audit Logs:** Send notifications for audit logs about events related to your Cortex XSIAM tenant.
    * **Cases:** Send notifications for specific cases.

    Not all data and log types can be sent to all external services. For more information, see Forward logs and data from Cortex XSIAM to external services.

[/only]

[only XDR CLOUD-PM CLOUD-RT DSPM]

- **Alert vs. issue format**: By default, new configurations use the issue format, but you can select the alert format if needed, when forwarding to email, Slack, or a syslog server. You cannot forward issues in the alert format to Splunk, Amazon SQS, Amazon S3, AWS Security Hub, or Webhook.
Existing legacy configurations are not automatically updated and continue to send notifications in the alert format. To use the issue format, edit the existing configuration.

    * **Agent Audit Logs:** Send notifications for audit logs reported by your Cortex XDR agents.
    * **Management Audit Logs:** Send notifications for audit logs about events related to your Cortex tenant.
    * **Cases**—Send notifications for specific cases.

### Note
Not all data and log types can be sent to all external services. For more information, see Forward logs and data from Cortex to external services.

[/only]

4. (Optional) Enter a description of the forwarding configuration.
5.  Click **Next**, and under **Scope**, filter which issues, cases, or logs you want included in a notification.

    For example, for a filter set to `Severity = Medium, Category = Configuration`, Cortex sends the issues or events matching this filter as a notification.
6. Click **Next**.
7. Select email or the external service you want to forward to.

**Email (Issues, cases, logs)**

[only XSIAM XDR CLOUD-PM CLOUD-RT]

1. Enable the email option and click **Email** to expand the form.
2. Enter the email address for your **Distribution List**.
3. For issue forwarding, you can define the **Grouping Timeframe**, which is the time frame, in minutes, to specify how often Cortex sends notifications. Every 20 issues aggregated within this time frame are sent together in one notification, sorted according to severity. To send a notification when one issue is generated, set the time frame to **`0`**. The grouping time frame for case and management audit log is 10 minutes and cannot be modified.
4. (Optional) Define your email configuration:
   1. In the **Distribution List**, add the email addresses to which you want to send email notifications.
   2. Choose whether you want Cortex to provide an auto-generated subject.
   3. Choose the format you want to send the email. If you choose **Alert**, you can choose the **Standard** or **Legacy** format. For more information about the legacy format, see [Log format for IOC and BIOC issues](../data-and-log-notification-formats/log-format-for-ioc-and-bioc-issues.md).
5. Choose whether you want Cortex to provide an auto-generated subject or enter your own subject.
6. By default, data is sent in the issue format. You can also choose **Alert** format, **Standard** or **Legacy**. For more information about the legacy format, see [Log format for IOC and BIOC issues](../data-and-log-notification-formats/log-format-for-ioc-and-bioc-issues.md).

[/only]

[only DSPM]

1. Enable the email option and click **Email** to expand the form.
2. Enter the email address for your **Distribution List**.
3. For issue forwarding, you can define the **Grouping Timeframe**, which is the time frame, in minutes, to specify how often Cortex Data Security sends notifications. Every 20 issues aggregated within this time frame are sent together in one notification, sorted according to severity. To send a notification when one issue is generated, set the time frame to **`0`**. The grouping time frame for case and management audit log is 10 minutes and cannot be modified.
4. (Optional) Define your email configuration:
   1. In the **Distribution List**, add the email addresses to which you want to send email notifications.
   2. Choose whether you want Cortex Data Security to provide an auto-generated subject.
   3. Choose the format you want to send the email. If you choose **Alert**, you can choose the **Standard** or **Legacy** format. For more information about the legacy format, see Log format for IOC and BIOC issues.
5. Choose whether you want Cortex Data Security to provide an auto-generated subject or enter your own subject.
6. By default, data is sent in the issue format. You can also choose **Alert** format, **Standard** or **Legacy**. For more information about the legacy format, see [Log format for IOC and BIOC issues](../data-and-log-notification-formats/log-format-for-ioc-and-bioc-issues.md).

[/only]

**Note:**
The **Grouping Timeframe** defines the time frame, in minutes, of how often Cortex sends notifications. Every 20 issues or 20 events aggregated within this time frame are sent together in one notification, sorted according to severity. To send a notification when one issue or event is generated, set the time frame to **`0`**.

**Syslog server (Issues, logs)**

1. Enable the Syslog option and click **Syslog** to expand the form.
2. Select a syslog receiver. Cortex displays the list of receivers integrated with your Cortex tenant.
3. Choose the format you want to send the syslog. If you choose **Alert**, you can choose the **Standard** or **Legacy** format. For more information about the legacy format, see [Log format for IOC and BIOC issues](../data-and-log-notification-formats/log-format-for-ioc-and-bioc-issues.md).

**Slack (Issues, cases)**

[only XSIAM XDR CLOUD-PM CLOUD-RT]

1. Enable the Slack option and click **Slack** to expand the form.
2. Enter the Slack channel name and select from the list of available channels. Slack channels are managed independently of Cortex in your Slack workspace. After integrating your Slack account with your Cortex tenant, Cortex displays a list of specific Slack channels associated with the integrated Slack workspace.
3. Choose the format you want to send to Slack. If you choose **Alert**, you can choose the **Standard** or **Legacy** format. For more information about the legacy format, see [Log format for IOC and BIOC issues](../data-and-log-notification-formats/log-format-for-ioc-and-bioc-issues.md).

[/only]

[only DSPM]

1. Enable the Slack option and click **Slack** to expand the form.
2. Enter the Slack channel name and select from the list of available channels. Slack channels are managed independently of Cortex Data Security in your Slack workspace. After integrating your Slack account with your Cortex Data Security tenant, Cortex Data Security displays a list of specific Slack channels associated with the integrated Slack workspace.
3. Choose the format you want to send the syslog. If you choose **Alert**, you can choose the **Standard** or **Legacy** format. For more information about the legacy format, see [Log format for IOC and BIOC issues](../data-and-log-notification-formats/log-format-for-ioc-and-bioc-issues.md).

[/only]

**Amazon S3, Amazon SQS, Splunk, or Webhook (Issues, cases)**

1. Enable the Amazon S3, Amazon SQS, Splunk, or Webhook option and click to expand the form.
2. Select the instance name.

[only XSIAM XDR CLOUD-PM CLOUD-RT]

**AWS Security Hub (Issues)**

[/only]

[only XSIAM]

1\. Enable the **AWS Security Hub** option and click to expand the form.

2\. Select the instance name.

[/only]

[only XDR]

1. Enable the AWS Security Hub option and select **AWS Security Hub** to expand the form.
2. Select the instance name.

[/only]

[only CLOUD-PM CLOUD-RT]

1. Enable the AWS Security Hub option and click **AWS Security Hub** to expand the form.
2. Select the instance name.

[/only]

8. Click **Next**.
9. Review the forwarding configuration and click **Create**.
