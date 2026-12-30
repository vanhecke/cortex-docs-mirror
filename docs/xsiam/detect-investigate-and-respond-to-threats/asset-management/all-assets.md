# All assets

Path: Cortex XSIAM Documentation > Detect, Investigate, and respond to threats > Asset management > All assets
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/asset-management/all-assets
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/asset-management/all-assets
Applies to: Cortex XSIAM, Cortex XDR
Products: cortex-xsiam
Summary: View and manage all discovered assets in Cortex XSIAM Asset Inventory.

The **All Assets** page provides a centralized repository containing information about all assets within your environment, including enterprise, multi-cloud, code, and external surfaces. Dedicated asset modules allow multi-method asset coverage, such as agent, agentless, logs, from various sources. Having full visibility of assets allows for timely incident response, effective threat hunting, and attack surface reduction.

[image: AssetInventory2__1_.gif]

**Inventory table**

When navigating to the **All Assets** page, the primary inventory table provides a high-level view of your entire landscape. The table displays general identifying information for each asset.

The table provides immediate security context by displaying a breakdown of the cases and issues attached to each asset, highlighting the number of high or critical risks in brackets.

> **Note:** **NOTE:** By default, the **All Assets** page applies an **Is Resource: No** filter to streamline your view. A resource is a supporting, provider-managed, or configuration-style entity, such as diagnostic settings, parameter objects, or audit and status records. Because these high-volume, low-signal entities describe how an asset is configured rather than representing a primary asset itself, they are hidden from the default view to reduce clutter and keep asset counts focused on primary entities. This is a view-level filter only; resources are not deleted or deduplicated. Resources remain fully stored, queryable, and viewable on demand by adjusting or clearing the filter on the **All Assets** page.

**Asset card**

Clicking an asset name in the table opens a unified asset card that consolidates its attributes and related risks. From this card, analysts can investigate all relevant normalized data and raw provider JSON connected to the asset, leave comments for other analysts, and use the Cortex Agentic Assistant to get AI-driven insights and recommendations.

**Asset classes**

To help you easily filter your inventory, assets are separated by their respective classes into dedicated sections under the **All Assets** menu. Note that the specific asset classes and types shown depend on your system licensing.

> **Note:** ### Note
>
> **Note:** To maintain an accurate and clutter-free asset inventory, an automated background cleanup process periodically removes outdated assets.
