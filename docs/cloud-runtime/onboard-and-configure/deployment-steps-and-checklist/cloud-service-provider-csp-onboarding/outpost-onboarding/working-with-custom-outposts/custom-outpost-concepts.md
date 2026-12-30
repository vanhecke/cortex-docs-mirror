# Custom outpost concepts

Path: Cortex Cloud Runtime Security > Onboard and Configure > Deployment steps and checklist > Cloud service provider (CSP) onboarding > Outpost onboarding > Working with custom outposts > Custom outpost concepts
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/custom-outpost-concepts
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/custom-outpost-concepts
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/working-with-custom-outposts/custom-outpost-concepts
Applies to: Cortex Cloud, Cortex Data Security
Products: cortex-cloud-runtime, cortex-cloud
Summary: Learn the concepts behind custom outposts: the Outpost networking options and the resources that Cortex Cloud creates for you in a custom outpost.

A custom outpost lets you choose which parts of the outpost infrastructure you own. Cortex Cloud creates and manages everything that you do not supply yourself. Before you plan a custom outpost, understand the choices that the Create Outpost wizard offers and what each choice means for your environment.

## How the outpost reaches the internet

Every custom outpost has an **Outpost networking** setting that defines how the outpost's scanner VMs reach the internet. You choose **Default**, **Custom**, or **Egress routing off** on the Global Settings page of the wizard. Your choice also defines how you select regions on the Regional Settings page.

For details about each option, see [Outpost networking options](custom-outpost-concepts/outpost-networking-options.md).

## What Cortex Cloud creates for you

Cortex Cloud creates the resources that the outpost needs, such as identities, roles, storage, queues, and security groups, with secure defaults. If you set **Outpost networking** to **Custom**, you supply the network, and Cortex Cloud creates everything else. Some resources are global to the outpost, and some are created in each region.

For the full lists for each CSP, see [What Cortex creates in a custom outpost](custom-outpost-concepts/what-cortex-creates-in-a-custom-outpost.md).

## What's next?

When you understand the concepts, [plan your custom outpost](plan-your-custom-outpost.md).
