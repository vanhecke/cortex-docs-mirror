# Custom outpost concepts

Path: Cortex XDR Documentation > Configure Cortex XDR > Cortex XDR Data Sources and Connectors > Cloud service provider (CSP) onboarding > Outpost onboarding > Working with custom outposts > Custom outpost concepts
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/custom-outpost-concepts
Products: cortex-xdr
Summary: Learn the concepts behind custom outposts: the Outpost networking options and the resources that Cortex XDR creates for you in a custom outpost.
> **Note:** **License type:** This feature is included with a Cortex XDR license that has the Cloud Posture Security or Cloud Runtime Security add-on.

A custom outpost lets you choose which parts of the outpost infrastructure you own. Cortex XDR creates and manages everything that you do not supply yourself. Before you plan a custom outpost, understand the choices that the Create Outpost wizard offers and what each choice means for your environment.

## How the outpost reaches the internet

Every custom outpost has an **Outpost networking** setting that defines how the outpost's scanner VMs reach the internet. You choose **Default**, **Custom**, or **Egress routing off** on the Global Settings page of the wizard. Your choice also defines how you select regions on the Regional Settings page.

For details about each option, see [Outpost networking options](custom-outpost-concepts/outpost-networking-options.md).

## What Cortex XDR creates for you

Cortex XDR creates the resources that the outpost needs, such as identities, roles, storage, queues, and security groups, with secure defaults. If you set **Outpost networking** to **Custom**, you supply the network, and Cortex XDR creates everything else. Some resources are global to the outpost, and some are created in each region.

For the full lists for each CSP, see [What Cortex creates in a custom outpost](custom-outpost-concepts/what-cortex-creates-in-a-custom-outpost.md).

## What's next?

When you understand the concepts, [plan your custom outpost](plan-your-custom-outpost.md).
