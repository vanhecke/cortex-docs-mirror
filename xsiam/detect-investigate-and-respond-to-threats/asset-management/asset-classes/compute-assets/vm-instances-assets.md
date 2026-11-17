---
description: Track the virtual machines running in your cloud and on-premises environments.
tags:
  - cortex-cloud
  - cortex-cloud-runtime
  - cortex-xsiam
---

# VM instances assets

The VM instances inventory shows every virtual machine (VM) that Cortex discovers in your connected cloud accounts and on-premises environments. Use it to see where your VMs run, their current state, how they connect to the network, and which Cortex scanners protect them. From the inventory you can open any VM to review its vulnerabilities, configuration issues, compliance results, and threat detections. As you add or remove instances, Cortex updates the inventory automatically.

Cortex discovers VM instances across these cloud platforms:<br>

* **Amazon Web Services (AWS)**: EC2 instances
* **Microsoft Azure**: Virtual machines
* **Google Cloud Platform (GCP)**: Compute Engine VM instances
* **Oracle Cloud Infrastructure (OCI)**: Compute instances
* **Alibaba Cloud**: ECS instances

### VM instances assets inventory

#### Required permissions

* To view the VM instances inventory, your role needs the **Asset Inventory: View** permission.
* Taking actions on assets requires the **Asset Inventory: View/Edit** permission.

#### How to access VM instances assets inventory

To access VM instances assets, go to **Inventory**, select **All Assets** → **Compute** → **VM Instances**.

The VM instances assets page includes a dashboard and an inventory table.

#### VM instances dashboard

The dashboard at the top of the page summarizes your VM instances:

* **Cloud Provider**: Number of VM instances on each cloud provider
* **VM Instance State**: Number of VM instances in each state. For example, **Running** or **Stopped**
* **OS Distro**: Number of VM instances running each operating system distribution

#### VM instances asset table

The following table describes the default exposed properties of the VM instances asset table.

| Column           | Description                                                                                                                           |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Name             | Name or hostname of the VM instance                                                                                                   |
| Type             | Type of the VM instance                                                                                                               |
| Provider         | Cloud account provider                                                                                                                |
| Operating System | Operating system running on the VM instance                                                                                           |
| OS Details       | Release or kernel version of the operating system                                                                                     |
| Host State       | Current state of the VM instance. For example, Running, Stopped, or Terminated                                                        |
| Scanners         | List of Cortex scanners that scan the VM instance. For example, Agentless Disk Scanner, XDR for Cloud, or Cortex CLI                  |
| Last Scan        | Time of the most recent scan of the VM instance, across all scanners and scan types (vulnerability, malware, secrets, and compliance) |
| Account          | Cloud account that the VM instance belongs to                                                                                         |
| Cloud Region     | Geographical location within a cloud provider's infrastructure where the VM instance runs. For example, `us-east-1`                   |
| VPC              | ID of the Virtual Private Cloud (VPC) that contains the VM instance                                                                   |
| Private IP       | Private IPv4 addresses assigned to the VM instance                                                                                    |
| Public IP        | Public IPv4 addresses associated with the VM instance                                                                                 |
| Last Observed    | Time Cortex last observed the VM instance                                                                                             |
| First Observed   | Time Cortex first discovered the VM instance                                                                                          |

The following additional properties are available from the column picker:

| Column                                                                                                      | Description                                                                                                  |
| ----------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| OS Distribution                                                                                             | Operating system distribution. For example, Ubuntu, RHEL, Amazon Linux, or Windows Server                    |
| Image OS                                                                                                    | Machine image used to launch the VM instance. For example, an AWS AMI                                        |
| Cloud Zone                                                                                                  | Availability zone of the VM instance. For example, `us-east-1a`                                              |
| Host FQDN                                                                                                   | Fully qualified domain name of the VM instance                                                               |
| Asset ID                                                                                                    | Unique ID of the VM instance in the asset inventory                                                          |
| Development Cycle Stages                                                                                    | Environment stage of the VM instance. For example, Production, Staging, or Development                       |
| Tags                                                                                                        | Cloud provider and user-defined tags on the VM instance                                                      |
| TAS Asset Type, TAS Foundation, TAS Cell ID, TAS Deployment Name, TAS Deployment Version, TAS System Domain | Tanzu Application Service (TAS) details. These are shown for VM instances that are part of a TAS environment |

#### VM instances asset details

The VM instance asset card provides a centralized view of a VM instance’s details, network, software, configuration issues, vulnerabilities, compliance results, and detections.

#### Ask the Agentic Assistant

In the VM Instances table, right-click a VM instance name and select **Open in Agentic Assistant**. The assistant opens with the VM instance name prefilled, so you can ask questions about that VM instance.

#### Asset card tabs

Which tabs appear depends on your licenses, the features you've enabled, and whether a Cortex XDR agent is installed on the VM instance.

**Overview** tab:

A summary of the VM instance:

* Insights and highlights, such as risk indicators, FIM events detected, and internet exposure
* Properties, including the cloud account, FQDN, public and private IPs, last scan time, and a link to the VM image the instance was created from
* Scan information and disk details
* Disk Details: The disks attached to the VM instance and how they are split into partitions and mounted. If the VM instance uses Logical Volume Manager (LVM), this section also shows its volume groups, logical volumes, and mount points.

**SBOM** tab: The Software Bill of Materials found on the VM instance, covering operating system packages and application dependencies. It includes package names, versions, licenses, and file paths.

**Security Controls** tab: The security controls that protect the VM instance, such as the Cortex XDR agent, and how effective each one is.

{% hint style="info" %}
**Note**: This tab is available when **Exposure Management** security controls are enabled.
{% endhint %}

**Network** tab: The VM instance's network setup: inbound and outbound security group rules, network interfaces, VPC or VNet, subnets, IP addresses, open ports, and paths that expose it to the internet.

{% hint style="info" %}
**Note**: This tab is available with the Cloud Posture license for AWS EC2, Azure, and GCP Compute Engine VM instances.
{% endhint %}

**Configurations** tab: Lists the cloud configuration issues found on the VM instance, checked against cloud security standards and benchmarks. Also shows the VM instance's raw cloud configuration.

**Vulnerabilities** tab: Lists the vulnerabilities (CVEs) in the operating system and application packages on the VM instance. For each one, it shows the severity, CVSS score, EPSS, Cortex risk score, affected package and version, whether an exploit exists, and how to fix it.

**Compliance** tab: Shows how the VM instance scores against compliance standards and benchmarks, such as CIS, NIST, and PCI-DSS. It lists passed and failed controls, with evidence for each violation.

**Code to Cloud** tab: Traces the VM instance back to where it came from: the Infrastructure-as-Code (IaC) templates, repositories, CI/CD pipelines, and commits that created it.

**Agent Information** tab: Details about the Cortex XDR agent on the VM instance, such as agent ID, version, content version, protection status, install date, and last seen time.

{% hint style="info" %}
**Note**: This tab is available only when a Cortex XDR agent is installed on the VM instance.
{% endhint %}

**Detection & Response** tab: Threat detections, behavioral threat protection alerts, BIOC events, prevention logs, and causality chains reported by the Cortex XDR agent.

{% hint style="info" %}
**Note**: This tab is available only when a Cortex XDR agent is installed on the VM instance
{% endhint %}

<br>
