# IBM Cloud security model and authentication
> Understand how Cortex authenticates to IBM Cloud with a read-only service ID API key, and how Cortex protects the key.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT
Topics: data-ingestion, onboarding
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-security-model-and-authentication, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-security-model-and-authentication, cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-security-model-and-authentication, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/ibm-cloud-cloud-onboarding/ibm-cloud-security-model-and-authentication

Cortex follows a security-first approach for IBM Cloud onboarding. Every permission granted to Cortex is read-only and has a clear purpose. This topic describes how Cortex authenticates to your IBM Cloud account, and how it protects the credential you provide.

## Why IBM Cloud uses an API key

For the other cloud service providers, Cortex uses keyless trust, such as OIDC-based workload identity federation, so no long-lived credentials are stored. IBM Cloud doesn't support this type of trust for external identity providers. Instead, Cortex authenticates with an API key that belongs to a read-only service ID in your account.

The Terraform authentication template creates the service ID and the API key. You then enter the API key in Cortex when you manually connect the cloud instance. IBM Cloud is the only cloud service provider for which Cortex stores a customer credential.

## Security principles

Cortex applies the following principles to IBM Cloud onboarding:

* **Read-only access:** The service ID has only Viewer and Reader roles and read-only custom roles. It can't create, change, or delete any resource in your account.
* **Least privilege:** Custom roles contain only the specific read actions that Cortex needs, for the services where no built-in role grants only read access.
* **Permission transparency:** The Terraform authentication template contains the complete set of roles and access policies. You can review the template before you run it.
* **Customer control:** You own the service ID and the API key. You can disable or delete them in the IBM Cloud console at any time to revoke Cortex access immediately.

## How Cortex protects the API key

Cortex protects the API key in the following ways:

* **Encryption at rest:** Cortex encrypts the API key with a dedicated encryption key for your tenant in Google Cloud Key Management Service (Cloud KMS). Cortex never stores the API key in plain text.
* **Separation of duties:** The Cortex service that receives and encrypts the API key can't decrypt it. Only the service that reads your account configuration can decrypt it.
* **Short-lived tokens:** Cortex doesn't send the API key with every request. It exchanges the API key for a short-lived IBM Cloud IAM access token, and uses the token to read your account configuration.
* **Masked display:** After you connect the cloud instance, Cortex displays only the last four characters of the API key.
* **Transport security:** The API key travels from your browser to Cortex over an encrypted connection only.

## Authentication flow

Cortex uses a single identity for all operations. The authentication flow works as follows:

1. Cortex decrypts the stored API key when it needs to access your account.
2. Cortex exchanges the API key for a short-lived IAM access token with the IBM Cloud IAM token service.
3. Cortex uses the access token to read your account configuration as the service ID.
4. When the token expires, Cortex requests a new one.

All requests run as the service ID, so you can audit Cortex activity in IBM Cloud Activity Tracker by filtering on the service ID.

## Credentials you manage

Two different IBM Cloud API keys are involved in onboarding. Keep them separate.

| API key | Who creates it | What it's used for | Stored by Cortex |
|---|---|---|---|
| Your administrator API key (`IC_API_KEY`) | You, before onboarding | Authenticates Terraform when you run the authentication template. | No |
| Service ID API key | The Terraform authentication template | Authenticates Cortex as the read-only service ID. | Yes, encrypted |

## API key lifecycle

The service ID API key doesn't expire on a schedule. Rotate it when your security policy requires it, or when you suspect the key is compromised. Rotation creates a new key while the current key is still valid, so Cortex keeps reading your account without interruption. For details, see [Rotate the IBM Cloud API key](rotate-the-ibm-cloud-api-key.md).

**Warning:**
**Important:** Terraform writes the API key value to the Terraform state file (`terraform.tfstate`). Store the state file securely and restrict access to it.
