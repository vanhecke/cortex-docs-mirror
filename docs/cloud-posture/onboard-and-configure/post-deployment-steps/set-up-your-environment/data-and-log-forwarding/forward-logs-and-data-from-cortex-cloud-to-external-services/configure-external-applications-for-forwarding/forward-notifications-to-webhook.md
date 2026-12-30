# Forward notifications to webhook

Path: Cortex Cloud Posture Management > onboard and configure > Post-deployment steps > Set up your environment > Data and log forwarding > Forward logs and data from Cortex Cloud to external services > Configure external applications for forwarding > Forward notifications to webhook
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/post-deployment-steps/set-up-your-environment/data-and-log-forwarding/forward-logs-and-data-from-cortex-cloud-to-external-services/configure-external-applications-for-forwarding/forward-notifications-to-webhook
Products: cortex-cloud-posture, cortex-cloud
Summary: Forward Cortex Cloud notifications to a webhook endpoint.
You can forward issues and cases to webhook.

> **Note:** ### Note
>
> **Note:** Cortex sends webhook notifications using its own predefined payload format. If your webhook endpoint requires the payload to be structured in a specific way — for example, the format expected by Google Chat or another third-party service — the notification will not be delivered successfully. Only endpoints that accept arbitrary JSON payloads are supported.

### Configure access in your firewall

Add the IP addresses for your tenant region to your firewall. For more information, refer to the list of ingress IPs in [Enable access to required PANW resources](../../../../../deployment-steps-and-checklist/activate-cortex-cloud/enable-access-to-required-panw-resources.md).

***

### Configure egress in Cortex Gateway

Before forwarding cases or issues to a webhook, you need to configure egress. Only a user with Account Admin or Instance Admin permissions can configure egress.

> **Warning:** To configure egress, you need to enter the FQDN (fully qualified domain name), without including the port or the path. For example, if the full URL is `https://webhook.mycompany.com/target_resource`, you would enter `webhook.mycompany.com`.

1. In the Cortex Gateway, go to **Permission Management** → **Egress Configurations** → **Path**.
2. Select the account name and tenant.
3. In the Flow field, select **Webhook**.
4. Enter the FQDN (full qualified domain name) of the webhook endpoint. For example, `webhook.mycompany.com`. Note that the path does not include HTTP or HTTPS.
5. Add the configuration.

***

### Complete external application configuration in Cortex Cloud

1. Go to **Settings** → **Configurations** → **Integrations** → **External Applications** → **Add Application** and select **Webhook**.
2. Enter the webhook URL. The URL can include a port, but the connection must be HTTPS.
3. Click **Verify**. If egress has not been configured in the Cortex Gateway, verification will fail.
4. After verification is successful, enter the instance name and optional description.
5. Show advanced settings to add HTTPS headers if required.
6. Enter the authentication token for secure access to your webhook endpoint.
7. Click **Test** to verify the connection, then click **Connect**.

***

### Configure notification forwarding

Follow the instructions for [Configure notification forwarding](../configure-notification-forwarding.md).
