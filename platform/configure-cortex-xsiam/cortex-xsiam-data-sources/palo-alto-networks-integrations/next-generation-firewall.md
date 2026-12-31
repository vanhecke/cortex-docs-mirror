# Next-Generation Firewall
> Configure Next-Generation Firewall ingestion for Cortex.
Applies to: XSIAM XDR CLOUD-RT
Topics: data-ingestion
Other versions: AGENTIX `../../../configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/palo-alto-networks-integrations/next-generation-firewall.md`; CLOUD-PM `../../../cortex-cloud-data-sources-and-connectors/palo-alto-networks-integrations/next-generation-firewall.md`
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/palo-alto-networks-integrations/next-generation-firewall, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/palo-alto-networks-integrations/next-generation-firewall, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/palo-alto-networks-integrations/next-generation-firewall

You can configure collecting Next-Generation Firewall logs and data using a data source, content pack integration (onboarded prior to July 26, 2026), or connector (onboarded after July 26, 2026):

[only XSIAM XDR]

| Next-Generation Firewall | Description |
|---|---|
| Data Source overview | You can forward firewall data from your Next-Generation Firewall (NGFW) and Panorama devices to Cortex. During onboarding or by editing an existing instance, you can select specific log types to ingest to optimize data consumption and reduce costs. |
| Link to Data Source instructions |

- [Ingest data from Next-Generation Firewall](next-generation-firewall/ingest-data-from-next-generation-firewall.md)

[/only]

[only CLOUD-RT]

| Next-Generation Firewall | Description |
|---|---|
| Data Source overview | You can forward firewall data from your Next-Generation Firewall (NGFW) and Panorama devices to Cortex XDR. |
| Link to Data Source instructions |

[/only]

- [Ingest Next-Generation Firewall logs using the Syslog collector](next-generation-firewall/ingest-next-generation-firewall-logs-using-the-syslog-collector.md)

|
| Links to content pack/integration details (onboarded prior to July 26, 2026) | The [PAN-OS by Palo Alto Networks](https://cortex.marketplace.pan.dev/marketplace/details/PANOS/) content pack manages Palo Alto Networks Firewalls and Panorama via API, allowing users to create, modify, and manage custom security policies, perform configuration commits, manage dynamic lists, perform system upgrades, and query various log types. It contains various playbooks, a classifier (Panorama Classifier) and mapper (Panorama Mapper), issue fields, issue types, and automations/scripts. It also includes the following integration:

- [Palo Alto Networks PAN-OS](https://xsoar.pan.dev/docs/reference/integrations/panorama): Use this integration to manage Palo Alto Networks Firewall and Panorama, including managing Prisma Access through Panorama, creating and managing security policies, and querying logs. This integration includes commands for managing the master key, checking dynamic updates status, downloading and installing various dynamic updates (for example, AntiVirus, WildFire, GlobalProtect Clientless VPN), listing and deleting policy rules (including new types like application-override, authentication, decryption, nat, and pbf), managing addresses and URL categories, retrieving rule hit counts, disabling rules, and performing hygiene checks on various security profiles and configurations.

|
| Link to connector (onboarded after July 26, 2026) | [Panorama](next-generation-firewall/panorama.md) |
