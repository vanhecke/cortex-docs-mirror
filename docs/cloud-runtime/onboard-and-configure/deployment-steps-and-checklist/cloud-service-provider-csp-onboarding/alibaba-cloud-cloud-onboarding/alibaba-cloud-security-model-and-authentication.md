# Alibaba Cloud security model and authentication

Path: Cortex Cloud Runtime Security > Onboard and Configure > Deployment steps and checklist > Cloud service provider (CSP) onboarding > Alibaba Cloud cloud onboarding > Alibaba Cloud security model and authentication
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/alibaba-cloud-cloud-onboarding/alibaba-cloud-security-model-and-authentication
Products: cortex-cloud-runtime, cortex-cloud
Summary: Review Alibaba Cloud security models and authentication requirements for Cortex Cloud onboarding.
Cortex Cloud implements a defense-in-depth security model built on the principle of least privilege. Every permission granted to Cortex Cloud has a clear purpose, and the permissions for discovery and permissions analysis are read-only. This section describes the security principles, authentication mechanisms, and operational safeguards that protect your Alibaba Cloud environment.

### **Security principles**

* **No static credentials:** Cortex Cloud never stores or exchanges static access keys. Authentication relies entirely on OIDC-based Workload Identity Federation with short-lived temporary credentials.
* **Minimal permissions by default:** Cortex Cloud operates with the minimum read-only permissions scoped to specific Alibaba Cloud services. If you enable agentless disk scanning, Cortex Cloud also receives permissions to create, share, and delete snapshots and image copies. These permissions apply only to resources that carry the `managed_by: paloaltonetworks` tag, so Cortex Cloud can't change your other resources. For details, see [Alibaba Cloud provider permissions](alibaba-cloud-provider-permissions/agentless-disk-scanning.md).
* **Permission transparency:** Every permissions is mapped to a specific Alibaba Cloud API action. The complete permission set is visible in the Terraform authentication template before deployment, allowing security review prior to granting access.
* **Cloud-native identity and trust:** Authentication uses Alibaba Cloud's native OIDC provider and STS service. All permissions and resources are provisioned through a customer-reviewed Terraform template to ensure transparency.

### **Authentication mechanisms**

Cortex Cloud uses a single OIDC-based identity flow for all operations (discovery, permissions analysis, and agentless disk scanning). Alibaba Cloud onboarding uses one identity for all access. The authentication flow works as follows:

1. The Cortex Service Account in the Cortex-managed GCP project obtains a GCP ID token with the audience `alibaba-cortex-wif-<tenantID>`.
2. The token is presented to the OIDC Identity Provider in the customer's Alibaba Cloud account.
3. The OIDC provider validates the token and Cortex Cloud calls Alibaba Cloud STS `AssumeRoleWithOIDC` at `sts.<region>.aliyuncs.com`.
4. STS issues temporary credentials with a session name of `Cortex-WIF-Session` and a maximum session duration of 55 minutes (3300 seconds).
5. Cortex Cloud uses the temporary credentials to assume the CortexPlatformRole and perform read-only discovery and permissions analysis. If you enabled agentless disk scanning, Cortex Cloud also uses the role to create and share the tagged snapshots that it scans.

### **Security considerations**

Cortex Cloud incorporates the following security considerations to protect your Alibaba Cloud environment:

* **No persistent credentials:** OIDC tokens have a maximum expiry of 1 hour (3600 seconds) and STS sessions expire after 55 minutes (3300 seconds). Credentials are never stored. Instead, they are obtained on demand and discarded after use.
* **Single identity, minimal blast radius:** A single RAM role limits the blast radius. Without agentless disk scanning, the role has only read-only permissions. With agentless disk scanning, the role's write permissions apply only to snapshots and image copies that carry the `managed_by: paloaltonetworks` tag.
* **Auditability:** All Cortex Cloud operations are logged in Alibaba Cloud ActionTrail under the session name Cortex-WIF-Session. SOC teams can monitor and audit all Cortex access patterns independently.
* **Operational control:** The CortexPlatformRole can be disabled or deleted at any time in the Alibaba Cloud console to immediately revoke Cortex Cloud access.
