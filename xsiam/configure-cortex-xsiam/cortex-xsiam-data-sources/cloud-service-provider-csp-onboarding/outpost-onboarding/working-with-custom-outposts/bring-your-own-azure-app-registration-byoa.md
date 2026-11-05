---
description: >-
  For Azure outposts with your own app registration (BYOA): deploy a standard or
  custom Azure outpost with your own pre-created Entra ID app registration and,
  optionally, your own scanner managed identi
---

# Bring your own Azure app registration (BYOA)

{% hint style="info" %}
**License type**: This feature is included with a Cortex XSIAM Premium license. It is also included with any other Cortex XSIAM product that has the Cloud Runtime Security add-on.
{% endhint %}

You can bring your own app registration (BYOA) to deploy a Cortex XSIAM Azure outpost with your own pre-created Microsoft Entra ID app registration, instead of having Cortex XSIAM create one. You can also bring your own scanner managed identities. This option is for organizations with strict governance policies that require control over Entra ID tenant-level resources. It is available for both standard and custom Azure outposts.

{% hint style="info" %}
**Note:** This topic applies only to Azure outposts where you turn on **Bring Your Own App Registration**. If Cortex creates the app registration for you, skip this topic.
{% endhint %}

{% hint style="warning" %}
**Important:** After you deploy the outpost, you cannot change whether it uses your own app registration. To switch, destroy the outpost and deploy it again. Decide before you deploy.
{% endhint %}

## How your own app registration differs

Without your own app registration, Cortex XSIAM creates the app registration and its federated identity credentials in your tenant during the deployment, using the tenant-scoped `Application.ReadWrite.All` permission.

With your own app registration:

* You own the app registration in your Entra ID directory.
* The Terraform runner identity has only object-scoped ownership of that one app registration, not a tenant-wide permission.
* Cortex XSIAM does not write to your tenant beyond that app registration.

## Who provides what

The following table shows what you create and what Cortex XSIAM creates when you deploy the outpost.

| You create once                                                     | Cortex XSIAM creates during the deployment                               |
| ------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| The Entra ID app registration and its service principal             | All federated identity credentials on your app registration              |
| Ownership of the app registration for the Terraform runner identity | All outpost infrastructure, such as storage, networking, and scanner VMs |
| (Optional) The scanner managed identities                           | The scanner managed identities, unless you provide your own              |

## Workflow for your own app registration

Follow these steps to deploy an Azure outpost with your own app registration:

1. Complete the [prerequisites for bringing your own app registration](bring-your-own-azure-app-registration-byoa/prerequisites-for-bringing-your-own-app-registration).
2. [Create the Azure app registration](bring-your-own-azure-app-registration-byoa/create-the-azure-app-registration) and its service principal in your Entra ID tenant, with [the shell script for Azure app registration](bring-your-own-azure-app-registration-byoa/the-shell-script-for-azure-app-registration) or in the Azure portal. Save the IDs.
3. Create the outpost, and enter the IDs in the wizard:
   * **Custom outpost:** See [Create a custom outpost](create-a-custom-outpost). You turn on **Bring Your Own App Registration** on the Global Settings page.
   * **Standard outpost:** See [Use your own app registration with a standard outpost](#use-your-own-app-registration-with-a-standard-outpost).
4. Deploy the Terraform template, and verify the outpost. Cortex XSIAM creates the federated identity credentials on your app registration, and everything else that the outpost needs.

## Use your own app registration with a standard outpost

You can bring your own app registration to a standard Azure outpost, without the other custom outpost options. In the outpost creation wizard, click **Show advanced settings**, and turn on **Bring Your Own App Registration**. The fields are the same as in the custom outpost wizard. For the procedure, see the Azure steps in [Create a standard outpost](../../working-with-standard-outposts/create-a-standard-outpost#step-2-define-the-outpost-with-the-outpost-creation-wizard).

You deploy the Terraform template with the same steps as any standard Azure outpost. The Terraform runner identity must be an owner of your app registration.

## What's next?

Continue with the following topics:

* [Prerequisites for bringing your own app registration](bring-your-own-azure-app-registration-byoa/prerequisites-for-bringing-your-own-app-registration)
* [Create the Azure app registration](bring-your-own-azure-app-registration-byoa/create-the-azure-app-registration)
* [The shell script for Azure app registration](bring-your-own-azure-app-registration-byoa/the-shell-script-for-azure-app-registration)
