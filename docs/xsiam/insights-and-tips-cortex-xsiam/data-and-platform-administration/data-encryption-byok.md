# Data encryption BYOK

Path: Cortex XSIAM Documentation > Insights & Tips - Cortex XSIAM > Data and platform administration > Data encryption BYOK
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/insights-and-tips-cortex-xsiam/data-and-platform-administration/data-encryption-byok
Products: cortex-xsiam
Summary: Learn how Cortex XSIAM encrypts tenant data and how Cortex BYOK lets you manage your own encryption keys.
### Default encryption

Tenant data is hosted on Google Cloud and encrypted at rest using envelope encryption: data encryption keys (DEKs) encrypt the data, and key encryption keys (KEKs) wrap the DEKs.

### Cortex BYOK

With Cortex BYOK, you generate and supply your own KEK, which is imported into a **dedicated, tenant-specific Key Management Service (KMS)** instance. Your KEK encrypts the DEKs that protect your tenant data, so you control the key used to protect your data.

* Two keys protect tenant data at rest: one for the data lake (BigQuery) and one for other services. You can use one key for both, or two separate keys.
* Key material is wrapped in transit and unwrapped only inside your tenant's KMS.
* All key operations (set up, import, rotate, and disable) are recorded in audit logs and trigger email notifications.
* Manage keys from Cortex Gateway.

See [Bring your own keys](../../onboard-cortex-xsiam/deployment-steps/activate-cortex-xsiam/bring-your-own-keys.md).
