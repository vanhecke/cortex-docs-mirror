# Generic Intel Feed

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Vendor-specific data sources and connectors > Generic > Generic Intel Feed
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/generic/generic-intel-feed
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/generic/generic-intel-feed
Applies to: Cortex XSIAM, Cortex AgentiX
Products: cortex-xsiam
Summary: Use Generic Intel Feed data with Cortex XSIAM.

> **Warning:** **Important**
>
> **Warning:** This connector is only available for tenants that onboarded after July 26, 2026. For tenants that onboarded before this date, use Marketplace to access the standalone integration. For more information, see [Marketplace](../../../marketplace.md).

This connector is available with any active Cortex XSIAM or Cortex AgentiX license.

Fetch threat intelligence indicators from generic CSV, JSON, plain text, RSS, and public DNS feeds, with extensive configuration options to support a wide variety of feed formats. Also provides the Generic Export Indicators Service to expose a list of indicators from the system as an outbound feed (EDL) for consumption by external products.

This connector includes the following sub-capabilities (Marketplace integrations link to PAN DEV for more information):

* [CSVFeed](https://xsoar.pan.dev/docs/reference/integrations/csv-feed)
* [EDL](https://xsoar.pan.dev/docs/reference/integrations/edl): Use the Generic Export Indicators Service integration to provide an endpoint with a list of indicators as a service for the system indicators.
* [JSON Feed](https://xsoar.pan.dev/docs/reference/integrations/json-feed)
* [Plain Text Feed](https://xsoar.pan.dev/docs/reference/integrations/plain-text-feed)
* [Public DNS Feed](https://xsoar.pan.dev/docs/reference/integrations/public-dns-feed)
* [RSS Feed](https://xsoar.pan.dev/docs/reference/integrations/rss-feed)

To configure this connector, follow the steps outlined in the configuration wizard.
