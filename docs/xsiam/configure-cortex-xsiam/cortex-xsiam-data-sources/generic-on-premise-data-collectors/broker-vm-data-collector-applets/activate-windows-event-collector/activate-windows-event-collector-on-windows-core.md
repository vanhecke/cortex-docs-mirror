# Activate Windows Event Collector on Windows Core

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Generic on-premise data collectors > Broker VM data collector applets > Activate Windows Event Collector > Activate Windows Event Collector on Windows Core
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/generic-on-premise-data-collectors/broker-vm-data-collector-applets/activate-windows-event-collector/activate-windows-event-collector-on-windows-core
Products: cortex-xsiam
Summary: Configure Windows Core event collection for Cortex XSIAM.
After you configure and register your Broker VM, activate your Windows Event Collector application on Windows Core OS (WCOS). WCOS is a stripped-down, lightweight version of Windows adapted to run on a wide variety of devices with minimal work compared to the previous way explained in [Activate Windows Event Collector]().

The Windows Event Collector (WEC) runs on the Broker VM, collecting event logs from Windows Servers, including Domain Controllers (DCs). The Windows Event Collector can be deployed in multiple setups and can be connected directly to multiple event generators (DCs or Windows Servers) or routed using one or more Windows Event Collectors. Behind each Windows Event Collector, there may be multiple generating sources.

To enable the collection of the event logs, you are configuring and establishing trust between the Windows Event Forwarding (WEF) collectors and the WEC. Establishing trust between the WEFs and the WEC is achieved by mutual authentication over TLS using server and client certificates. The WEF, a WinRM plugin, runs under the Network Service account. Therefore, you need to provide the WEFs with the relevant certificates and grant the account access permissions to the private key used for client authentication, for example, to authenticate with WEC.

> **Warning:** Prerequisites
>
> **Warning:** * [Set up and configure Broker VM](../../../../data-management/broker-vm/set-up-and-configure-broker-vm.md)
> * Broker VM version 8.0 and later
> **Warning:** * You know Windows Active Directory and Domain Controllers.
> * You must configure different settings related to the FQDN where the instructions differ depending on whether you are configuring a standalone Broker VM or High Availability (HA) cluster.
> **Warning:** * **Standalone broker**\
> A FQDN must be configured for the standalone broker as configured in your local DNS server. Therefore, the Broker VM is registered in DNS, its FQDN is resolvable from the events forwarder (Windows server), and the Broker VM FQDN is configured. For more information, see [Edit Broker VM Configuration](../../../../data-management/broker-vm/manage-broker-vm/edit-broker-vm-configuration.md).
> **Warning:** * **HA cluster**\
> A FQDN must be configured in the cluster settings as configured in your local DNS server, which points to a Load Balancer. For more information, see [Configure High Availability Cluster](../../../../data-management/broker-vm/broker-vm-high-availability-cluster/configure-high-availability-cluster.md).
> **Warning:** * Windows Server 2012 R2 or later.

After ingestion, Cortex XSIAM normalizes and saves the Windows event logs in the dataset `xdr_data`. The normalized logs are also saved in a unified format in `microsoft_windows_raw`. This enables you to search the data using XQL queries, build correlation rules, and generate dashboards based on the data.

Perform the following procedures in the order listed below.


## Parts

- [Part 2](activate-windows-event-collector-on-windows-core--02-task-1-add-configure-and-activate-a-windows-event-collector.md)
- [Part 3](activate-windows-event-collector-on-windows-core--03-task-6-apply-the-wef-group-policy.md)
