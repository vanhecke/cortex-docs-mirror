# Cisco ASA firewalls and AnyConnect`
> Use Cisco ASA firewalls and AnyConnect data for Cortex AgentiX.
Applies to: AGENTIX
src: cortex-agentix/configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/cisco/cisco-asa-firewalls-and-anyconnect

You can configure collecting Cisco ASA firewall and AnyConnect VPN logs using a content pack integration (onboarded prior to July 26, 2026) or connector (onboarded after July 26, 2026):

| Cisco ASA firewalls and AnyConnect vendor | Description |
|---|---|
| Link to content pack/integration instructions (onboarded prior to July 26, 2026) | The [Cisco ASA](https://cortex.marketplace.pan.dev/marketplace/details/CiscoASA/) content pack interacts with the Cisco Adaptive Security Appliance Software via an API to manage interfaces, rules, and network objects. The content pack includes the following integration:

- [Cisco Adaptive Security Appliance Software](https://xsoar.pan.dev/docs/reference/integrations/cisco-asa): Use this integration to manage interfaces, rules, and network objects on the Cisco Adaptive Security Appliance Software platform. This integration includes commands for listing and managing network object groups, local user groups, local users, time ranges, security object groups, user objects, interface information, configuration backup, and creating, listing, getting, editing, and deleting firewall rules, along with the command to save the running configuration to memory (**`cisco-asa-write-memory`**).

|
| Link to connector (onboarded after July 26, 2026) | [Cisco ASA](../../../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/cisco/cisco-asa.md) |
