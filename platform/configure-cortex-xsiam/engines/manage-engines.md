# Manage engines
> Manage Cortex engines and load-balancing groups for integrations and automation.
Applies to: XSIAM AGENTIX
Other versions: XDR CLOUD-PM CLOUD-RT `../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/engines/manage-engines.md`
src: cortex-xsiam/configure-cortex-xsiam/engines/manage-engines, cortex-agentix/configure-cortex-agentix/engines/manage-engines

[only XSIAM]

Go to **Settings** → **Configurations** → **Data Broker** → **Engines** to manage engines and load-balancing groups.

[/only]

[only AGENTIX]

Go to **Settings** → **Configurations** → **Engines** to manage engines and load-balancing groups.

[/only]

### View engine details

The **Engines** page lists each engine's name, host, status, connection state, and other details.

### Manage load-balancing groups

[only XSIAM]

Use separate load-balancing groups for different integrations, instances, or critical tasks. You can also separate internal engines from SaaS product engines. For unconnected AWS accounts, create separate groups to avoid a single point of failure for integrations that use STS.

[/only]

[only AGENTIX]

Use separate load-balancing groups to isolate engines for different integrations, instances, or critical tasks. Managed Security Service Providers can also separate internal engines from SaaS product engines. Create separate groups for unconnected AWS accounts to avoid a single point of failure for integrations that use STS.

[/only]

Select **Load-Balancing Group** → **Add to new group** to create a group and assign engines.

[only XSIAM]

* Add a connected engine to a load-balancing group.
* Move an engine from one group to another.
* Create multiple load-balancing groups and assign engines to each group.

[/only]

[only AGENTIX]

* Add a connected engine to a load-balancing group
* Move an engine from one group to another
* Create multiple groups and assign engines to each group

[/only]

Each engine can belong to one group. A group is deleted when its last engine is removed.

[only XSIAM]

Before you remove the last engine from a group, check whether any integration instances use it. Assign **Run** on to a different engine or to no engine in each affected integration instance. Otherwise, Cortex XSIAM displays an error.

[/only]

[only AGENTIX]

Before removing the last engine from a group, check whether any integration instances use it. Assign **Run** on to a different engine or to no engine in each affected integration instance. Otherwise, Cortex AgentiX displays an error.

[/only]

### Upgrade an engine

[only XSIAM]

This option applies only to Shell installations. For other installation methods, remove the engine and install it again. See [upgrade-an-engine](upgrade-an-engine.md).

[/only]

[only AGENTIX]

This option applies only to shell installations. For other installation methods, remove the engine and install it again. See [Upgrade an engine](../../configure-cortex-agentix/engines/upgrade-an-engine.md).

[/only]

### Get engine logs

[only XSIAM]

Pulling logs from the engine allows administrators and Palo Alto Networks support to inspect engine connectivity, execution failures, daemon statuses (`d1.log`), system resource limits, and network errors between the engine and the AgentiX server or target endpoints.\
Engine logs are stored in `/var/log/demisto`. For multiple engines, logs are stored in `/var/log/demisto/<engine-name>`. For example, use `var/log/demisto.d1_e1`.

[/only]

[only AGENTIX]

Pulling logs from the engine allows administrators and Palo Alto Networks support to inspect engine connectivity, execution failures, daemon statuses (`d1.log`), system resource limits, and network errors between the engine and the AgentiX server or target endpoints.

Engine logs are stored in `/var/log/demisto`. For multiple engines, logs are stored in `/var/log/demisto/<engine_name>`. For example, use `var/log/demisto.d1_e1`.

[/only]

### Edit engine configuration

When an engine connects to the Cortex server, the server manages the configuration centrally. If you modify `d1.config` locally on the remote machine, those changes can be overwritten whenever the engine updates or synchronizes with the server.

Editing the engine configuration directly within the tenant ensures that custom configurations (such as proxy settings, concurrency limits, memory allocations, or custom certificates) persist through engine upgrades and daemon restarts.

[only XSIAM]

**Note:**
This option applies only to Shell installations.

For more information, see [configure-engines](configure-engines.md).

[/only]

[only AGENTIX]

**Note:**
Relevant for Shell installations.

For more information, see [Configure engines](configure-engines.md).

[/only]

### Download engine configuration

The downloaded configuration file contains the initial authorization tokens, server URL, port information, and setup metadata required for an engine instance to pair with the Cortex server. It is primarily used during the initial installation or when re-registering/re-deploying an engine without having to rebuild its configuration from scratch.

Download `d1.conf` to view its attribute values.

### Delete an engine

[only XSIAM]

Delete an engine from Cortex XSIAM. To remove it from the remote machine, see [remove-an-engine](remove-an-engine.md).

[/only]

[only AGENTIX]

Delete an engine from Cortex AgentiX. To remove it from the remote machine, see [Remove an engine](remove-an-engine.md).

[/only]
