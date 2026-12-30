# Configure external applications for forwarding

Path: Cortex XSIAM Documentation > Onboard Cortex XSIAM > Post-deployment > Data and log forwarding > Forward logs and data from Cortex XSIAM to external services > Configure external applications for forwarding
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/onboard-cortex-xsiam/post-deployment/data-and-log-forwarding/forward-logs-and-data-from-cortex-xsiam-to-external-services/configure-external-applications-for-forwarding
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/post-deployment-steps/set-up-your-environment/data-and-log-forwarding/forward-logs-and-data-from-cortex-cloud-to-external-services/configure-external-applications-for-forwarding
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/post-deployment-steps/set-up-your-environment/data-and-log-forwarding/forward-logs-and-data-from-cortex-cloud-to-external-services/configure-external-applications-for-forwarding
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/onboard-cortex-xdr/post-deployment-steps/set-up-your-environment/data-and-log-forwarding/forward-logs-and-data-from-cortex-xdr-to-external-services/configure-external-applications-for-forwarding
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Products: cortex-xsiam, data-retention
Summary: Configure external applications in Cortex XSIAM to forward cases, issues, and logs to email, Slack, syslog, Amazon S3, Amazon SQS, Splunk, and webhooks.

Cases, issues, and logs can be forwarded to third-party external services. The external service must be configured in Cortex XSIAM before you set up notification forwarding.

Only cases and issues can be forwarded to Slack, Amazon S3, Amazon SQS, Splunk, and Webhook. Only issues can be forwarded to AWS Security Hub. Before forwarding cases or issues to Splunk, Amazon S3, Amazon SQS, or Webhook, you need to configure egress in the Cortex Gateway.

You do not need to configure egress for email, Slack, or syslog forwarding. No prior configuration is required to send data or logs to an email distribution list.

> **Note:** ### Note
>
> **Note:** You can configure external applications using either of these methods:
>
> **Note:** * Pre-configuration: Navigate to **Settings → Configurations → Integrations → External Applications** and follow the setup guide for your specific service:
> * forward-notifications-to-amazon-sqs
> **Note:** * forward-notifications-to-amazon-s3
> * forward-notifications-to-aws-security-hub
> **Note:** * forward-notifications-to-splunk
> * forward-notifications-to-webhook
> **Note:** * integrate-a-syslog-receiver
> * integrate-slack-for-outbound-notifications
> **Note:** * In-workflow configuration: Navigate to **Settings → Configurations → General → Notifications → Add Forwarding Notifications**. Define the configuration and notification scope, then click **Add Application** and complete the setup steps for your chosen service.
