# Manage engines

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Engines > Manage engines
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/engines/manage-engines
Products: cortex-xsiam
Summary: Manage Cortex XSIAM engines and load-balancing groups for integrations and automation.
Go to **Settings** → **Configurations** → **Data Broker** → **Engines** to manage engines and load-balancing groups.

### View engine details

The **Engines** page lists each engine's name, host, status, connection state, and other details.

### Manage load-balancing groups

Use separate load-balancing groups for different integrations, instances, or critical tasks. You can also separate internal engines from SaaS product engines. For unconnected AWS accounts, create separate groups to avoid a single point of failure for integrations that use STS.

Select **Load-Balancing Group** → **Add to new group** to create a group and assign engines.

* Add a connected engine to a load-balancing group.
* Move an engine from one group to another.
* Create multiple load-balancing groups and assign engines to each group.

Each engine can belong to one group. A group is deleted when its last engine is removed.

Before you remove the last engine from a group, check whether any integration instances use it. Assign **Run** on to a different engine or to no engine in each affected integration instance. Otherwise, Cortex XSIAM displays an error.

### Upgrade an engine

This option applies only to Shell installations. For other installation methods, remove the engine and install it again. See upgrade-an-engine.

### Get engine logs

Pulling logs from the engine allows administrators and Palo Alto Networks support to inspect engine connectivity, execution failures, daemon statuses (`d1.log`), system resource limits, and network errors between the engine and the AgentiX server or target endpoints.\
Engine logs are stored in `/var/log/demisto`. For multiple engines, logs are stored in `/var/log/demisto/<engine-name>`. For example, use `var/log/demisto.d1_e1`.

### Edit engine configuration

When an engine connects to the AgentiX server, the server manages the configuration centrally. If you modify `d1.config` locally on the remote machine, those changes can be overwritten whenever the engine updates or synchronizes with the server.

Editing the engine configuration directly within the tenant ensures that custom configurations (such as proxy settings, concurrency limits, memory allocations, or custom certificates) persist through engine upgrades and daemon restarts.

> **Note:** This option applies only to Shell installations.

For more information, see configure-engines.

### Download engine configuration

The downloaded configuration file contains the initial authorization tokens, server URL, port information, and setup metadata required for an engine instance to pair with the AgentiX server. It is primarily used during the initial installation or when re-registering/re-deploying an engine without having to rebuild its configuration from scratch.

Download `d1.conf` to view its attribute values.

### Delete an engine

Delete an engine from Cortex XSIAM. To remove it from the remote machine, see remove-an-engine.
