---
description: View and manage all discovered assets in Cortex XSIAM Asset Inventory.
tags:
  - cortex-xsiam
---

# All assets

The **All Assets** page provides a centralized repository containing information about all assets within your environment, including enterprise, multi-cloud, code, and external surfaces. Dedicated asset modules allow multi-method asset coverage, such as agent, agentless, logs, from various sources. Having full visibility of assets allows for timely incident response, effective threat hunting, and attack surface reduction.

![AssetInventory2\_\_1\_.gif](https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-f996f8d4e5f9a9ca6dd8e959d7bcf8a110ced72b%2Fe82da3d91d250b4e3df266a522172cec53d1188535b16c057ae4941066d6fa38.gif?alt=media)

**Inventory table**

When navigating to the **All Assets** page, the primary inventory table provides a high-level view of your entire landscape. The table displays general identifying information for each asset.

The table provides immediate security context by displaying a breakdown of the cases and issues attached to each asset, highlighting the number of high or critical risks in brackets.

{% hint style="info" %}
**NOTE:** By default, the **All Assets** page applies an **Is Resource: No** filter to streamline your view. A resource is a supporting, provider-managed, or configuration-style entity, such as diagnostic settings, parameter objects, or audit and status records. Because these high-volume, low-signal entities describe how an asset is configured rather than representing a primary asset itself, they are hidden from the default view to reduce clutter and keep asset counts focused on primary entities. This is a view-level filter only; resources are not deleted or deduplicated. Resources remain fully stored, queryable, and viewable on demand by adjusting or clearing the filter on the **All Assets** page.
{% endhint %}

**Asset card**

Clicking an asset name in the table opens a unified asset card that consolidates its attributes and related risks. From this card, analysts can investigate all relevant normalized data and raw provider JSON connected to the asset, leave comments for other analysts, and use the Cortex Agentic Assistant to get AI-driven insights and recommendations.

**Asset classes**

To help you easily filter your inventory, assets are separated by their respective classes into dedicated sections under the **All Assets** menu. Note that the specific asset classes and types shown depend on your system licensing.

{% hint style="info" %}
### Note

To maintain an accurate and clutter-free asset inventory, an automated background cleanup process periodically removes outdated assets.
{% endhint %}
