# Next Generation Firewall
> Ingest next-generation firewall data into Cortex.
Applies to: XSIAM XDR CLOUD-RT
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/generic-on-premise-data-collectors/broker-vm-data-collector-applets/syslog-collector-applet/next-generation-firewall, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/generic-on-premise-data-collectors/broker-vm-data-collector-applets/syslog-collector-applet/next-generation-firewall, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/generic-on-premise-data-collectors/broker-vm-data-collector-applets/syslog-collector-applet/next-generation-firewall

[only XSIAM CLOUD-RT]

You can configure collecting Next-Generation Firewall logs and data using an integration configured in Data Sources & Integrations or from Marketplace:

[/only]

[only XDR]

You can configure collecting Next-Generation Firewall logs and data using a data source, content pack integration (onboarded prior to July 26, 2026), or connector (onboarded after July 26, 2026):

[/only]

| Next-Generation Firewall | Description |
|---|---|
| Data Source overview | You can forward firewall data from your Next-Generation Firewall (NGFW) and Panorama devices to Cortex. |
| Link to Data Source instructions |

[only XSIAM]

- Ingest data from Next-Generation Firewall

- [Ingest Next-Generation Firewall logs using the Syslog Collector](next-generation-firewall/ingest-next-generation-firewall-logs-using-the-syslog-collector.md)

|
| Links to content pack/integration details | The [PAN-OS by Palo Alto Networks](https://cortex.marketplace.pan.dev/marketplace/details/PANOS/) content pack manages Palo Alto Networks Firewalls and Panorama via API, allowing users to create, modify, and manage custom security policies, perform configuration commits, manage dynamic lists, perform system upgrades, and query various log types. It contains various playbooks, a classifier (Panorama Classifier) and mapper (Panorama Mapper), issue fields, issue types, and automations/scripts. It also includes the following integration:

[/only]

[only XDR CLOUD-RT]

- [Ingest data from Next-Generation Firewall](../../../palo-alto-networks-integrations/next-generation-firewall/ingest-data-from-next-generation-firewall.md)

- [Ingest Next-Generation Firewall logs using the Syslog collector](../../../../../configure-cortex-xdr/cortex-xdr-data-sources/palo-alto-networks-integrations/next-generation-firewall/ingest-next-generation-firewall-logs-using-the-syslog-collector.md)

[/only]

[only XDR]

|
| Links to content pack/integration details (onboarded prior to July 26, 2026) | The [PAN-OS by Palo Alto Networks](https://cortex.marketplace.pan.dev/marketplace/details/PANOS/) content pack manages Palo Alto Networks Firewalls and Panorama via API, allowing users to create, modify, and manage custom security policies, perform configuration commits, manage dynamic lists, perform system upgrades, and query various log types. It contains various playbooks, a classifier (Panorama Classifier) and mapper (Panorama Mapper), issue fields, issue types, and automations/scripts. It also includes the following integration:

[/only]

[only CLOUD-RT]

|
| Links to content pack/integration details | The [PAN-OS by Palo Alto Networks](https://cortex.marketplace.pan.dev/marketplace/details/PANOS/) content pack manages Palo Alto Networks Firewalls and Panorama via API, allowing users to create, modify, and manage custom security policies, perform configuration commits, manage dynamic lists, perform system upgrades, and query various log types. It contains various playbooks, a classifier (Panorama Classifier) and mapper (Panorama Mapper), issue fields, issue types, and automations/scripts. It also includes the following integration:

[/only]

- [Palo Alto Networks PAN-OS](https://xsoar.pan.dev/docs/reference/integrations/panorama): Use this integration to manage Palo Alto Networks Firewall and Panorama, including managing Prisma Access through Panorama, creating and managing security policies, and querying logs. This integration includes commands for managing the master key, checking dynamic updates status, downloading and installing various dynamic updates (for example, AntiVirus, WildFire, GlobalProtect Clientless VPN), listing and deleting policy rules (including new types like application-override, authentication, decryption, nat, and pbf), managing addresses and URL categories, retrieving rule hit counts, disabling rules, and performing hygiene checks on various security profiles and configurations.

[only XSIAM CLOUD-RT]

|

[/only]

[only XDR]

|
| Link to connector (onboarded after July 26, 2026) | [Panorama](../../../palo-alto-networks-integrations/next-generation-firewall/panorama.md) |

[/only]
