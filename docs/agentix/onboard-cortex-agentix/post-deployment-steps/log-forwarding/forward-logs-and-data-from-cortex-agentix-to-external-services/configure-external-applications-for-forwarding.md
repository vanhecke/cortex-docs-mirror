# Configure external applications for forwarding

Path: Cortex AgentiX Documentation > Onboard Cortex AgentiX > Post-deployment steps > Log forwarding > Forward Cortex AgentiX logs and data to external services > Configure external applications for forwarding
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/onboard-cortex-agentix/post-deployment-steps/log-forwarding/forward-logs-and-data-from-cortex-agentix-to-external-services/configure-external-applications-for-forwarding
Products: cortex-agentix
Summary: Configure Cortex AgentiX external applications and Cortex Gateway egress for forwarding cases, issues, and logs to third-party services.
Cases, issues, and logs can be forwarded to third-party external services. The external service must be configured in Cortex AgentiX before you set up notification forwarding.

Only cases and issues can be forwarded to Slack, Amazon S3, Amazon SQS, Splunk, and Webhook. Only issues can be forwarded to AWS Security Hub. Before forwarding cases or issues to Splunk, Amazon S3, Amazon SQS, or Webhook, you need to configure egress in the Cortex Gateway.

You do not need to configure egress for email, Slack, or syslog forwarding. No prior configuration is required to send data or logs to an email distribution list.

> **Note:** You can configure external applications using either of these methods:
>
> **Note:** * Pre-configuration: Navigate to **Settings → Configurations → Integrations → External Applications** and follow the setup guide for your specific service:
> * forward-notifications-to-amazon-sqs
> **Note:** * forward-notifications-to-amazon-s3
> * forward-notifications-to-aws-security-hub
> **Note:** * Forward notifications to Splunk
> * Forward notifications to webhook
> **Note:** * integrate-a-syslog-receiver
> * integrate-slack-for-outbound-notifications
> **Note:** * In-workflow configuration: Navigate to **Settings → Configurations → General → Notifications → Add Forwarding Notifications**. Define the configuration and notification scope, then click **Add Application** and complete the setup steps for your chosen service.
