---
description: >-
  Custom outposts let you control parts of the outpost infrastructure, such as
  how the outpost reaches the internet, the network (BYON), or the Azure app
  registration (BYOA), to meet strict governance r
tags:
  - cortex-xsiam
  - data-ingestion
  - onboarding
---

# Working with custom outposts

{% hint style="info" %}
**License type**: This feature is included with a Cortex XSIAM Premium license. It is also included with any other Cortex XSIAM product that has the Cloud Runtime Security add-on.
{% endhint %}

Custom outposts are for organizations whose governance, network, or identity policies require control over parts of the outpost infrastructure that Cortex XSIAM creates for a standard outpost. With a custom outpost, you choose which parts you own, and Cortex XSIAM creates the rest. Custom outposts are available for AWS, Azure, and GCP.

This topic explains the benefits and considerations to take into account before choosing to create a custom outpost. While we generally recommend working with standard outposts, custom outposts might be right for you.

## Matrix for deciding between standard and custom outposts

The following table compares standard and custom outposts.

|                              | Standard outpost                                                              | Custom outpost                                                                                        |
| ---------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| **Wizard**                   | The outpost creation wizard                                                   | The **Custom Outpost** wizard, with **Global Settings**, **Regional Settings**, and **Summary** pages |
| **Outbound internet access** | Through an egress proxy that Cortex XSIAM manages                             | **Default**, **Custom**, or **Egress routing off**                                                    |
| **Network**                  | Cortex XSIAM creates it                                                       | Cortex XSIAM creates it, or you bring your own                                                        |
| **Azure app registration**   | Cortex XSIAM creates it, or you bring your own                                | Cortex XSIAM creates it, or you bring your own                                                        |
| **Regions**                  | Selected from a list                                                          | Selected from a list, or added one at a time with your network resource IDs                           |
| **Deployment**               | (AWS) CloudFormation, automated or manual. Terraform for AWS, Azure, and GCP. | (AWS) CloudFormation, automated or manual. Terraform for AWS, Azure, and GCP.                         |

## Bring your own network (BYON) and bring your own app registration (BYOA)

A custom outpost offers the following options, which you use in combination with each other. You choose them on the Global Settings page of the wizard.

* **Outpost networking:** Defines how the outpost's scanner VMs reach the internet. Set **Outpost networking** to **Custom** to bring your own network (BYON). You provide the VPC or virtual network, subnets, and, optionally, a proxy. For details, see [Outpost networking options](working-with-custom-outposts/custom-outpost-concepts/outpost-networking-options) and [Custom networking (BYON)](working-with-custom-outposts/custom-networking-byon).
* **(Azure) Bring Your Own App Registration:** Use your own pre-created Microsoft Entra ID app registration, and, optionally, your own scanner managed identities, instead of having Cortex XSIAM create them. This option is also called bring your own app registration (BYOA), and was previously documented as bring your own Azure app. For details, see [Bring your own Azure app registration (BYOA)](working-with-custom-outposts/bring-your-own-azure-app-registration-byoa).

You can use each option on its own or combine them.

## When to choose a custom outpost

A standard outpost is fully automated and is the recommended path for most deployments. Choose a custom outpost only if you have a requirement that a standard outpost does not meet, for example:

* Your network team must own the network that the scanner VMs run in, and the subnet-level security controls.
* All outbound traffic must go through an existing corporate forward proxy, TLS-inspecting proxy, or firewall.
* The outpost must not have outbound internet access.
* (Azure) Your organization does not allow a third party to create app registrations or grant admin consent in your tenant.

## Custom outpost workflow

Follow these steps to deploy a custom outpost:

1. Learn the [custom outpost concepts](working-with-custom-outposts/custom-outpost-concepts).
2. [Plan your custom outpost](working-with-custom-outposts/plan-your-custom-outpost).
3. If you set **Outpost networking** to **Custom**, complete the [custom networking prerequisites](working-with-custom-outposts/custom-networking-byon/custom-networking-prerequisites).
4. (Azure) If you bring your own app registration, complete the [prerequisites](working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/prerequisites-for-bringing-your-own-app-registration), and [create the Azure app registration](working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/create-the-azure-app-registration).
5. [Create a custom outpost](working-with-custom-outposts/create-a-custom-outpost).
6. If you set **Outpost networking** to **Custom**, [maintain your network after deployment](working-with-custom-outposts/custom-networking-byon/maintain-your-network-after-deployment).

If you encounter issues, see [Custom outpost troubleshooting](working-with-custom-outposts/custom-outpost-troubleshooting).
