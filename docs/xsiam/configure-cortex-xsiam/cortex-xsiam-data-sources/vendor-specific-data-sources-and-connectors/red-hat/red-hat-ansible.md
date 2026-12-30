# Red Hat Ansible

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Vendor-specific data sources and connectors > Red Hat > Red Hat Ansible
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/red-hat/red-hat-ansible
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/red-hat/red-hat-ansible
Applies to: Cortex XSIAM, Cortex AgentiX
Products: cortex-xsiam
Summary: Use Red Hat Ansible automation in Cortex XSIAM.

> **Warning:** **Important**
>
> **Warning:** This connector is only available for tenants that onboarded after July 26, 2026. For tenants that onboarded before this date, use Marketplace to access the standalone integration. For more information, see [Marketplace](../../../marketplace.md).

This connector is available with any active Cortex XSIAM or Cortex AgentiX license.

Red Hat Ansible is an IT automation tool for configuring systems, deploying software, and orchestrating advanced IT tasks. This connector groups Ansible-powered integrations that manage a wide range of targets directly from Cortex — Linux and Windows hosts, Cisco IOS/NXOS network devices, Kubernetes, VMware, DNS records, certificates (ACME/OpenSSL), public clouds (Azure, Alibaba Cloud, Hetzner Cloud), and Ansible Automation Platform. The Ansible engine is self-contained and pre-configured, exposing Ansible modules as commands so you can use them without needing to know Ansible.

This connector includes the following sub-capabilities (Marketplace integrations link to PAN DEV for more information):

* [AnsibleACME](https://xsoar.pan.dev/docs/reference/integrations/ansible-acme): Control Automatic Certificate Management Environment on Linux hosts.
* [AnsibleAlibabaCloud](https://xsoar.pan.dev/docs/reference/integrations/ansible-alibaba-cloud): Manage Alibaba Cloud Elastic Compute Instances.
* [AnsibleAzure](https://xsoar.pan.dev/docs/reference/integrations/ansible-azure): Manage Azure resources.
* [AnsibleCiscoIOS](https://xsoar.pan.dev/docs/reference/integrations/ansible-cisco-ios): Cisco IOS Platform management over SSH.
* [AnsibleCiscoNXOS](https://xsoar.pan.dev/docs/reference/integrations/ansible-cisco-nxos): Cisco NX-OS Platform management over SSH.
* [AnsibleDNS](https://xsoar.pan.dev/docs/reference/integrations/ansible-dns): Manage DNS records using NSUpdate.
* [AnsibleHCloud](https://xsoar.pan.dev/docs/reference/integrations/ansible-h-cloud): Manage your Hetzner Cloud environment.
* [AnsibleKubernetes](https://xsoar.pan.dev/docs/reference/integrations/ansible-kubernetes): Manage Kubernetes.
* [AnsibleLinux](https://xsoar.pan.dev/docs/reference/integrations/ansible-linux): Agentlesss Linux host management over SSH.
* [AnsibleMicrosoftWindows](https://xsoar.pan.dev/docs/reference/integrations/ansible-microsoft-windows): Agentless Windows host management over WinRM.
* [AnsibleOpenSSL](https://xsoar.pan.dev/docs/reference/integrations/ansible-open-ssl): Control OpenSSL on a remote Linux hosts.
* [AnsibleTower](https://xsoar.pan.dev/docs/reference/integrations/ansible-tower): Scale IT automation, manage complex deployments, and speed productivity.
* [AnsibleVMware](https://xsoar.pan.dev/docs/reference/integrations/ansible-v-mware): Manage VMware vSphere Server, Guests, and ESXi Hosts.

To configure this connector, follow the steps outlined in the configuration wizard.
