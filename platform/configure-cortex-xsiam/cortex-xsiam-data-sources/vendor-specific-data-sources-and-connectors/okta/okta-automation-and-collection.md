# Okta Automation and Collection
> Configure Okta automation and collection for Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/okta/okta-automation-and-collection, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/okta/okta-automation-and-collection, cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/okta/okta-automation-and-collection, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/okta/okta-automation-and-collection, cortex-agentix/configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/okta/okta-automation-and-collection

**Warning:**
**Important**

[only XSIAM XDR AGENTIX]

[shared B0041]

[/only]

[only XSIAM]

Okta integrates with Cortex to help security teams understand and respond to identity threats as they emerge. It provides visibility into each user's groups, roles, and application access to streamline investigations, and enables identity-centric response actions such as suspending accounts, forcing password resets, and prompting step-up authentication. The connector also collects Okta authentication and audit logs, Okta Advanced Server Access (ASA) audit events, and Okta Auth0 logs, and supports Identity Access Management (IAM) CRUD operations for employee lifecycle processes.

[/only]

[only XDR]

Okta integrates with Cortex to help security teams understand and respond to identity threats as they emerge. It provides visibility into each user's groups, roles, and application access to streamline investigations, and enables identity-centric response actions such as suspending accounts, forcing password resets, and prompting step-up authentication.

[/only]

[only CLOUD-PM CLOUD-RT]

[shared B0042]

[/only]

[only CLOUD-PM]

Okta integrates with Cortex to help security teams understand and respond to identity threats as they emerge.

[/only]

[only CLOUD-RT AGENTIX]

Okta integrates with Cortex to help security teams understand and respond to identity threats as they emerge. It provides visibility into each user's groups, roles, and application access to streamline investigations, and enables identity-centric response actions such as suspending accounts, forcing password resets, and prompting step-up authentication. The connector also supports Identity Access Management (IAM) CRUD operations for employee lifecycle processes.

[/only]

[shared B0024]

[only XSIAM]

* [Okta Event Collector](https://xsoar.pan.dev/docs/reference/integrations/okta-event-collector): Collects the events log for authentication and Audit provided by Okta admin API. This sub-capability is available with any active Cortex XSIAM license.
* [Okta IAM](https://xsoar.pan.dev/docs/reference/integrations/okta-iam): Integrate with Okta's Identity Access Management service to execute CRUD operations to employee lifecycle processes. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [Okta v2](https://xsoar.pan.dev/docs/reference/integrations/okta-v2): Integration with Okta's cloud-based identity management service. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [OktaASA](https://xsoar.pan.dev/docs/reference/integrations/okta-asa): Okta Advanced Server Access integration for Cortex XSIAM allows you to fetch logs of a wide range of configuration, enrollment, authentication, and authorization events that occur within the product and on your servers. This sub-capability is available with any active Cortex XSIAM license.
* [OktaAuth0EventCollector](https://xsoar.pan.dev/docs/reference/integrations/okta-auth0-event-collector): Okta Auth0 logs event collector integration for Cortex XSIAM. This sub-capability is available with any active Cortex XSIAM license.

[/only]

[only XDR CLOUD-RT]

* [Okta IAM](https://xsoar.pan.dev/docs/reference/integrations/okta-iam): Integrate with Okta's Identity Access Management service to execute CRUD operations to employee lifecycle processes. This sub-capability is available with any active Cortex Posture Security, Cortex, or Cortex license.
* [Okta v2](https://xsoar.pan.dev/docs/reference/integrations/okta-v2): Integration with Okta's cloud-based identity management service. This sub-capability is available with any active Cortex Posture Security, Cortex, or Cortex license.

[/only]

[only CLOUD-PM AGENTIX]

* [Okta IAM](https://xsoar.pan.dev/docs/reference/integrations/okta-iam): Integrate with Okta's Identity Access Management service to execute CRUD operations to employee lifecycle processes. This connector is available with any active Cortex Posture Security, Cortex, or Cortex license.
* [Okta v2](https://xsoar.pan.dev/docs/reference/integrations/okta-v2): Integration with Okta's cloud-based identity management service. This connector is available with any active Cortex Posture Security, Cortex, or Cortex license.

[/only]

[shared B0025]
