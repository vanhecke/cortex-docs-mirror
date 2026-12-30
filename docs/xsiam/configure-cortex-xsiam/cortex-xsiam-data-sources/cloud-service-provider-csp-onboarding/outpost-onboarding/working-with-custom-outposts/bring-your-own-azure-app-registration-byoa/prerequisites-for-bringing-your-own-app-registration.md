# Prerequisites for bringing your own app registration

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Outpost onboarding > Working with custom outposts > Bring your own Azure app registration (BYOA) > Prerequisites for bringing your own app registration
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/prerequisites-for-bringing-your-own-app-registration
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/prerequisites-for-bringing-your-own-app-registration
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/prerequisites-for-bringing-your-own-app-registration
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/prerequisites-for-bringing-your-own-app-registration
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/prerequisites-for-bringing-your-own-app-registration
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam, data-ingestion, onboarding
Summary: For Azure outposts with your own app registration (BYOA): confirm the identities, tools, and permissions that you need before you create the app registration.

> **Note:** **Note:** This topic applies only to Azure outposts where you turn on **Bring Your Own App Registration**. If Cortex creates the app registration for you, skip this topic.

This topic lists the prerequisites and permissions that you need to deploy an Azure outpost with your own app registration.

Complete the checks below before you start the deployment procedure, whether you use the recommended shell script or the manual Azure portal path.

> **Warning:** **Important:** Before you begin, ensure that you have Cortex XSIAM console access with the outpost creation entitlement.

## Step 1. Recognize the identities involved

The following identities are involved when you bring your own app registration.

* **App Registration Creator**: The user that initially sets up the app registration and service principal (either by running a script or manually using the Azure portal).\
  \
  Ensure the identity that runs the setup script or performs the manual Azure portal steps holds the `Application Developer` role (or higher) on the tenant. (either by [running a script](the-shell-script-for-azure-app-registration.md) or [manually using the Azure portal](create-the-azure-app-registration.md)).
* **Terraform Runner Identity**: The Azure identity that deploys the outpost by executing `terraform apply`, and the same identity used for all future outpost upgrades. This can be either a user account (for example, an administrator signed in via `az login`) or a service principal that an authorized user impersonates. In either case, the identity must have the required permissions to create and manage the outpost's Azure resources.\
  \
  Ensure you have the object ID of the Terraform Runner Identity that executes `terraform apply`. You can retrieve the ID by running this command: `az ad sp show --id <client-id> --query id -o tsv`

> **Note:** **Note:** Confusing which permissions are needed by which identity is the most common cause of deployment failure.

## Step 2. Meet the tooling and account prerequisites

Confirm that the tooling and account requirements below are in place before you start.

* **Azure CLI**: Version 2.x or later (for the recommended shell script approach), or Azure Portal access (for manual setup)
* **Terraform**: Version specified in the outpost bundle
* **Cortex XSIAM account**: Active account with Azure Outpost entitlement
* **Azure subscription**: A dedicated Azure subscription for the outpost. The subscription should not contain other workloads and should be free of other resources.
* **Entra ID tenant:** Identify the Entra ID tenant where you want the app registration to live. This is the "home tenant" that hosts (or trusts) the Azure subscriptions Cortex XSIAM scans. Do not create the app registration in a separate monitored-workload tenant, because Cortex authenticates from the home tenant into the monitored subscription.
* **Scanner managed identities (optional):** If you bring your own scanner managed identities, create the identities in the outpost subscription and the same Entra ID tenant. Keep them in a resource group whose name is 2 to 90 characters, starts with a letter or digit, and contains only letters, digits, hyphens, and underscores.

## Step 3. Set permissions by identity

The permissions your identities need differ by role and by lifecycle stage. Review the tables below to confirm that the App Registration Creator has the setup-time permissions and that the Terraform Runner Identity has the persistent deploy-and-upgrade permissions.

### App Registration Creator permissions

The following permissions are needed only during initial setup. You can revoke the access that these permissions grant after setup.

**Application Developer (primary)**
- Scope: 
- Why needed: 
ORApplication Administrator (as required only for adding a service principal as an owner of the app registration)
OR
Global Administrator (sufficient but overprivileged)
 | Entra ID tenant | Create the app registration and service principal.
Add owners
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| Privileged Role Administrator (optional)                                                                                                                                                                                                       | Entra ID tenant | Required only if granting the optional `Application.Read.All` admin consent for Entra ID app inventory.The optional `Application.Read.All` admin consent enables Cortex's Entra ID application inventory feature, which discovers and displays all app registrations and enterprise applications in your Entra ID tenant so you can see which applications have access to your Azure resources and detect over-privileged or unused apps. If you do not need this inventory, skip the Privileged Role Administrator role. The outpost itself deploys and scans normally without it.
 |

### Terraform Runner Identity permissions

The following permissions are persistent and must remain in place for the life of the outpost. They are relevant during deployment and when upgrading.

| Role / permission | Scope | Why needed |
| --- | --- | --- |
| Owner of the BYO App Registration | Object-scoped (one AppReg only) | Add and/or remove federated identity credentials (FICs). Granted automatically by the setup script via `--tf-runner-object-id <GUID>`. |
| Contributor (or Owner, which also includes User Access Administrator) | Azure subscription | Provision outpost infrastructure: UAMIs, storage, networking, scanner VMs |
| User Access Administrator (or Owner, which also includes Contributor) | Azure subscription | Create role assignments between UAMIs and scanned resources |

> **Note:** **Note:** Bringing your own app registration uses a least-privilege security model by eliminating the need for tenant-level Microsoft Graph permissions. The Terraform runner service principal modifies the app registration and writes federated identity credentials strictly through direct object ownership. This ownership-based approach ensures secure resource isolation, keeping the app registration strictly scoped to its own environment so it does not read or enumerate other tenant applications. By relying on ownership rather than directory permissions, this approach bypasses the need for tenant-level admin consent (such as `Application.ReadWrite.OwnedBy`), offering a highly secure alternative to the `Application.ReadWrite.All` permission used by standard outposts.

## What's next?

If you encounter issues, see [Custom outpost troubleshooting](../custom-outpost-troubleshooting.md).

When you meet the prerequisites, [create the Azure app registration](create-the-azure-app-registration.md).
