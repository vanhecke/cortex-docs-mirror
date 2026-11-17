---
description: >-
  Learn the concepts behind custom outposts: the Outpost networking options and
  the resources that Cortex XSIAM creates for you in a custom outpost.
tags:
  - cortex-xsiam
  - data-ingestion
  - onboarding
---

# Custom outpost concepts

{% hint style="info" %}
**License type**: This feature is included with a Cortex XSIAM Premium license. It is also included with any other Cortex XSIAM product that has the Cloud Runtime Security add-on.
{% endhint %}

A custom outpost lets you choose which parts of the outpost infrastructure you own. Cortex XSIAM creates and manages everything that you do not supply yourself. Before you plan a custom outpost, understand the choices that the Create Outpost wizard offers and what each choice means for your environment.

## How the outpost reaches the internet

Every custom outpost has an **Outpost networking** setting that defines how the outpost's scanner VMs reach the internet. You choose **Default**, **Custom**, or **Egress routing off** on the Global Settings page of the wizard. Your choice also defines how you select regions on the Regional Settings page.

For details about each option, see [Outpost networking options](custom-outpost-concepts/outpost-networking-options).

## What Cortex XSIAM creates for you

Cortex XSIAM creates the resources that the outpost needs, such as identities, roles, storage, queues, and security groups, with secure defaults. If you set **Outpost networking** to **Custom**, you supply the network, and Cortex XSIAM creates everything else. Some resources are global to the outpost, and some are created in each region.

For the full lists for each CSP, see [What Cortex creates in a custom outpost](custom-outpost-concepts/what-cortex-creates-in-a-custom-outpost).

## What's next?

When you understand the concepts, [plan your custom outpost](plan-your-custom-outpost).
