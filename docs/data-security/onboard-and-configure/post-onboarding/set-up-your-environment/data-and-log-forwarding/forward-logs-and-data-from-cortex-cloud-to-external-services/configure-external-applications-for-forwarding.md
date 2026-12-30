# Configure external applications for forwarding

Path: Cortex Data Security Documentation > Onboard and configure > Post-deployment steps > Set up your environment > Data and log forwarding > Forward logs and data from Cortex Data Security to external services > Configure external applications for forwarding
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/post-onboarding/set-up-your-environment/data-and-log-forwarding/forward-logs-and-data-from-cortex-cloud-to-external-services/configure-external-applications-for-forwarding
Products: cortex-data-security
Summary: Configure external applications to receive Cortex Data Security notifications.
Cases, issues, and logs can be forwarded to third-party external services. The external service must be configured in Cortex Data Security before you set up notification forwarding.

Only cases and issues can be forwarded to Slack, Amazon S3, Amazon SQS, Splunk, and Webhook. Before forwarding cases or issues to Splunk, Amazon S3, Amazon SQS, or Webhook, you need to configure egress in the Cortex Gateway.

You do not need to configure egress for email, Slack, or syslog forwarding. No prior configuration is required to send data or logs to an email distribution list.

> **Note:** ### Note
>
> **Note:** You can configure external applications using either of these methods:
>
> **Note:** * Pre-configuration: Navigate to **Settings → Configurations → Integrations → External Applications** and follow the setup guide for your specific service:
> * [Forward notifications to Amazon SQS](configure-external-applications-for-forwarding/forward-notifications-to-amazon-sqs.md)
> **Note:** * [Forward notifications to Amazon S3](configure-external-applications-for-forwarding/forward-notifications-to-amazon-s3.md)
> * [Forward notifications to Splunk](configure-external-applications-for-forwarding/forward-notifications-to-splunk.md)
> **Note:** * [Forward notifications to webhook](configure-external-applications-for-forwarding/forward-notifications-to-webhook.md)
> * [Integrate a syslog receiver](configure-external-applications-for-forwarding/integrate-a-syslog-receiver.md)
> **Note:** * [Integrate Slack for outbound notifications](configure-external-applications-for-forwarding/integrate-slack-for-outbound-notifications.md)
> * In-workflow configuration: Navigate to **Settings → Configurations → General → Notifications → Add Forwarding Notifications**. Define the configuration and notification scope, then click **Add Application** and complete the setup steps for your chosen service.
