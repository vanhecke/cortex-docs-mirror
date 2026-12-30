# Discord Webhook URL detected in code

ID: appsec/appsec_secret_376
Severity: High
Tags: cortex-cloud, appsec

Discord Webhook URLs allow posting messages to Discord channels. Exposed webhooks could be used to spam your Discord server, impersonate your bot, phish users, or leak sensitive information to your community. While not as critical as API keys, they should still be protected. Regenerate the webhook if exposed.

## Response

Delete the exposed Discord webhook and create a new one. Review recent messages in the channel for unauthorized posts. Implement webhook URL rotation policies.
