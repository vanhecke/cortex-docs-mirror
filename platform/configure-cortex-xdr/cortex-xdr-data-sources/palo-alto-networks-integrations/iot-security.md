# IoT Security
> Configure Palo Alto Networks data integration for Cortex XDR.
Applies to: XDR
Other versions: AGENTIX `../../../configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/palo-alto-networks-integrations/iot-security.md`; AGENTIX `../../../configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/palo-alto-networks-integrations/iot-security/iot-security.md`; XSIAM `../../../configure-cortex-xsiam/cortex-xsiam-data-sources/palo-alto-networks-integrations/iot-security.md`; XSIAM `../../../configure-cortex-xsiam/cortex-xsiam-data-sources/palo-alto-networks-integrations/iot-security/iot-security.md`
src: cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/palo-alto-networks-integrations/iot-security

You can configure collecting IoT Security logs and data using an integration configured in Data Sources or from Marketplace:

| IoT Security | Description |
|---|---|
| Data Source overview | The Palo Alto Networks IoT Security solution discovers unmanaged devices, detects behavioral anomalies, recommends policy based on risk, and automates enforcement without the need for additional sensors or infrastructure. The Cortex XDR IoT Security integration enables you to ingest alerts and device information from your IoT Security instance. |
| Link to Data Source instructions |

- [Ingest alerts and assets from IoT Security](../../../configure-cortex-xsiam/cortex-xsiam-data-sources/palo-alto-networks-integrations/iot-security/ingest-alerts-and-assets-from-iot-security.md) (Deprecated)

- [Ingest alerts and assets from Device Security](../../../configure-cortex-xsiam/cortex-xsiam-data-sources/palo-alto-networks-integrations/iot-security/ingest-alerts-and-assets-from-device-security.md)

|
| Links to content pack/integration details | The [IoT by Palo Alto Networks](https://cortex.marketplace.pan.dev/marketplace/details/PaloAltoNetworks_IoT/) content pack enables Cortex XDR to integrate with the Palo Alto Networks IoT Security Portal for retrieving device details, listing and managing alerts and vulnerabilities, and integrating with ticketing systems like ServiceNow for streamlined incident response. It contains the **PANW IoT ServiceNow Tickets Check** playbook, the **PANW IoT Incident Handling with ServiceNow** playbook, the **PANW IoT Alert Handling with ServiceNow** playbook, the **`iot-security-get-raci`** automation script, the **iot-security-alert-post-processing** automation script, the **`iot-security-check-servicenow`** automation script, and the **iot-security-vuln-post-processing** automation script, along with the IoT Alert and IoT Vulnerability issue types and custom issue fields.

- [Palo Alto Networks IoT](https://xsoar.pan.dev/docs/reference/integrations/palo-alto-networks-io-t): Use this integration to wrap around the IoT Security Portal APIs for operations such as getting a device detail by ID, listing devices, listing alerts and vulnerabilities, and resolving alerts and vulnerabilities. The integration provides the API wrapper that supports actions for retrieving device information and managing IoT alerts and vulnerabilities.

|
