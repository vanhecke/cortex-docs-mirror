# ServiceNow Automation and Collection
> Configure ServiceNow automation and collection for Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/servicenow/servicenow-automation-and-collection, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/servicenow/servicenow-automation-and-collection, cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/servicenow/servicenow-automation-and-collection, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/servicenow/servicenow-automation-and-collection, cortex-agentix/configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/servicenow/servicenow-automation-and-collection

**Warning:**
**Important**

[only XSIAM XDR AGENTIX]

[shared B0041]

[/only]

[only XSIAM]

ServiceNow is an IT service management platform that helps streamline security-related service management and IT operations. It provides a service-centric CMDB that proactively analyzes service-impacting changes, identifies issues, and eliminates outages. Cortex integrates with ServiceNow to create, update, query, and delete tickets and table records, perform Identity Lifecycle Management, collect audit and syslog events, and connect to ServiceNow MCP servers for agentic AI workflows.

[/only]

[only XDR]

ServiceNow is an IT service management platform that helps streamline security-related service management and IT operations.

[/only]

[only CLOUD-PM CLOUD-RT]

[shared B0042]

[/only]

[only CLOUD-PM AGENTIX]

ServiceNow is an IT service management platform that helps streamline security-related service management and IT operations. It provides a service-centric CMDB that proactively analyzes service-impacting changes, identifies issues, and eliminates outages. Cortex integrates with ServiceNow to create, update, query, and delete tickets and table records, perform Identity Lifecycle Management, and connect to ServiceNow MCP servers for agentic AI workflows.

[/only]

[only CLOUD-RT]

ServiceNow is an IT service management platform that helps streamline security-related service management and IT operations. It provides a service-centric CMDB that proactively analyzes service-impacting changes, identifies issues, and eliminates outages. Cortex integrates with ServiceNow to create, update, query, and delete tickets and table records, perform Identity Lifecycle Management, collect audit and syslog events, and connect to ServiceNow MCP servers for agentic AI workflows.

[/only]

[shared B0024]

[only XSIAM]

* [ServiceNow CMDB](https://xsoar.pan.dev/docs/reference/integrations/service-now-cmdb): ServiceNow CMDB is a service-centric foundation that proactively analyzes service-impacting changes, identifies issues, and eliminates outages. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [ServiceNow Event Collector](https://xsoar.pan.dev/docs/reference/integrations/service-now-event-collector): Use this integration to fetch audits, syslog transactions, cases, and outbound HTTP logs from ServiceNow as Cortex XSIAM events. This sub-capability is available with any active Cortex XSIAM license.
* [ServiceNow IAM](https://xsoar.pan.dev/docs/reference/integrations/service-now-iam): Integrate with ServiceNow's services to execute CRUD operations for employee lifecycle processes. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* ServiceNow MCP: Use this integration to connect securely with a ServiceNow Model Context Protocol (MCP) server and access its tools in real time. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license with the Attack Surface Management (ASM) or Exposure Management add-on.
* [ServiceNow v2](https://xsoar.pan.dev/docs/reference/integrations/service-now-v2): Use The ServiceNow IT Service Management (ITSM) solution to modernize the way you manage and deliver services to your users. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.

[/only]

[only XDR CLOUD-RT]

* [ServiceNow CMDB](https://xsoar.pan.dev/docs/reference/integrations/service-now-cmdb): ServiceNow CMDB is a service-centric foundation that proactively analyzes service-impacting changes, identifies issues, and eliminates outages. This sub-capability is available with any active Cortex Posture Security, Cortex, or Cortex license.
* [ServiceNow IAM](https://xsoar.pan.dev/docs/reference/integrations/service-now-iam): Integrate with ServiceNow's services to execute CRUD operations for employee lifecycle processes. This sub-capability is available with any active Cortex Posture Security, Cortex, or Cortex license.
* ServiceNow MCP: Use this integration to connect securely with a ServiceNow Model Context Protocol (MCP) server and access its tools in real time. This sub-capability is available with any active Cortex Posture Security, Cortex, or Cortex license with the Attack Surface Management (ASM) or Exposure Management add-on.
* [ServiceNow v2](https://xsoar.pan.dev/docs/reference/integrations/service-now-v2): Use The ServiceNow IT Service Management (ITSM) solution to modernize the way you manage and deliver services to your users. This sub-capability is available with any active Cortex Posture Security, Cortex, or Cortex license.

[/only]

[only CLOUD-PM]

* [ServiceNow CMDB](https://xsoar.pan.dev/docs/reference/integrations/service-now-cmdb): ServiceNow CMDB is a service-centric foundation that proactively analyzes service-impacting changes, identifies issues, and eliminates outages. This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [ServiceNow IAM](https://xsoar.pan.dev/docs/reference/integrations/service-now-iam): Integrate with ServiceNow's services to execute CRUD operations for employee lifecycle processes. This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* ServiceNow MCP: Use this integration to connect securely with a ServiceNow Model Context Protocol (MCP) server and access its tools in real time. This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license with the Attack Surface Management (ASM) or Exposure Management add-on.
* [ServiceNow v2](https://xsoar.pan.dev/docs/reference/integrations/service-now-v2): Use The ServiceNow IT Service Management (ITSM) solution to modernize the way you manage and deliver services to your users. This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.

[/only]

[only AGENTIX]

* [ServiceNow IAM](https://xsoar.pan.dev/docs/reference/integrations/service-now-iam): Integrate with ServiceNow's services to execute CRUD operations for employee lifecycle processes. This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* ServiceNow MCP: Use this integration to connect securely with a ServiceNow Model Context Protocol (MCP) server and access its tools in real time. This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license with the Attack Surface Management (ASM) or Exposure Management add-on.
* [ServiceNow v2](https://xsoar.pan.dev/docs/reference/integrations/service-now-v2): Use The ServiceNow IT Service Management (ITSM) solution to modernize the way you manage and deliver services to your users. This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.

[/only]

[shared B0025]
