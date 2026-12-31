# IoT Security
Applies to: AGENTIX
Other versions: AGENTIX `iot-security/iot-security.md`; XDR `../../../configure-cortex-xdr/cortex-xdr-data-sources/palo-alto-networks-integrations/iot-security.md`; XSIAM `../../../configure-cortex-xsiam/cortex-xsiam-data-sources/palo-alto-networks-integrations/iot-security.md`; XSIAM `../../../configure-cortex-xsiam/cortex-xsiam-data-sources/palo-alto-networks-integrations/iot-security/iot-security.md`
src: cortex-agentix/configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/palo-alto-networks-integrations/iot-security

You can configure collecting IoT Security logs and data using an integration configured in a content pack integration (onboarded prior to July 26, 2026) or connector (onboarded after July 26, 2026):

| Collection Method | Description |
|---|---|
| Links to content pack/integration details (onboarded prior to July 26, 2026) | The [IoT by Palo Alto Networks](https://cortex.marketplace.pan.dev/marketplace/details/PaloAltoNetworks_IoT/) content pack enables Cortex XSIAM to integrate with the Palo Alto Networks IoT Security Portal for retrieving device details, listing and managing alerts and vulnerabilities, and integrating with ticketing systems like ServiceNow for streamlined incident response. It contains the **PANW IoT ServiceNow Tickets Check** playbook, the **PANW IoT Incident Handling with ServiceNow** playbook, the **PANW IoT Alert Handling with ServiceNow** playbook, the **`iot-security-get-raci`** automation script, the **iot-security-alert-post-processing** automation script, the **`iot-security-check-servicenow`** automation script, and the **iot-security-vuln-post-processing** automation script, along with the IoT Alert and IoT Vulnerability issue types and custom issue fields.

- [Palo Alto Networks IoT](https://xsoar.pan.dev/docs/reference/integrations/palo-alto-networks-io-t): Use this integration to wrap around the IoT Security Portal APIs for operations such as getting a device detail by ID, listing devices, listing alerts and vulnerabilities, and resolving alerts and vulnerabilities. The integration provides the API wrapper that supports actions for retrieving device information and managing IoT alerts and vulnerabilities.

|
| Link to connector (onboarded after July 26, 2026) | [IoT Security](iot-security/iot-security.md) |
