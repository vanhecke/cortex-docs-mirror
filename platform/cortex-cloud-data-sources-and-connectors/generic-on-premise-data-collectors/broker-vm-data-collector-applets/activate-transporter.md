# Activate Transporter
> Configure Transporter applet for Cortex.
Applies to: CLOUD-PM CLOUD-RT DSPM
Other versions: XSIAM `../../../configure-cortex-xsiam/cortex-xsiam-data-sources/generic-on-premise-data-collectors/broker-vm-data-collector-applets/activate-transporter.md`
src: cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/generic-on-premise-data-collectors/broker-vm-data-collector-applets/activate-transporter, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/generic-on-premise-data-collectors/broker-vm-data-collector-applets/activate-transporter, data-security-documentation/cortex-data-security-data-sources-and-connectors/generic-on-premise-data-collectors/broker-vm-data-collector-applets/activate-transporter

[only CLOUD-PM DSPM]

**Note:**
Requires the Cortex add-on.

The Transporter over Broker VM enables secure communication between Cortex and your self-hosted integrations such as [Version Control Systems (VCS)](../../../application-security/onboard-data-sources/onboard-version-control-systems.md) and [SonarQube Server](../../../application-security/onboard-data-sources/ingest-third-party-data-sources/sonarqube.md) without exposing your internal network to the cloud.

Whether you need a Transporter depends on your domain's accessibility. A direct connection to a private domain fails because Cortex cannot reach the on-premises host.

* **Private domains**: A Transporter is required. Because Cortex cannot directly reach on-premises hosts, a direct connection to a private domain will fail. The Transporter bridges this connection securely without exposing your internal network
* **Public domains**: A Transporter is not needed

For domain-specific requirements and configuration steps, refer to the onboarding guide specific to your particular integration.

[/only]

[only CLOUD-RT]

The Transporter over Broker VM enables secure communication between Cortex Cloud and self-hosted integrations, such as Version Control Systems (VCS) and SonarQube Server.

Whether you need a Transporter depends on your domain's accessibility:

* **Private domains**: A Transporter is required. Because Cortex Cloud cannot directly reach on-premises hosts, a direct connection to a private domain will fail. The Transporter bridges this connection securely without exposing your internal network
* **Public domains**: A Transporter is not needed. Configure an egress rule instead

[/only]

## Prerequisites

[only CLOUD-PM CLOUD-RT]

* Permissions: To configure and manage Transporter applet settings, you must have permissions to manage Broker Service configurations (such as an Instance Administrator)
* [Set up and configure Broker VM](../../../configure-cortex-xsiam/data-management/broker-vm/set-up-and-configure-broker-vm.md)
* Custom CA certificate: If your services use a custom or self-signed Certificate Authority (CA), you must upload a CA certificate bundle (intermediate and root CA) to the Broker VM Trusted CA Certificate setting. The Transporter applet has no CA certificate setting of its own. See [Configure the Broker VM settings](../../../configure-cortex-xsiam/data-management/broker-vm/set-up-and-configure-broker-vm.md)
* Confirm that your Broker is v 28 or above
* Whitelist IP addresses to enable access to Cortex resources. The IP addresses for the Transporter are in the Broker VM Resources section of the [Enable access to required PANW resources](../../../onboard-and-configure/deployment-steps-and-checklist/activate-cortex-cloud/enable-access-to-required-panw-resources.md) document
* Open port `4052`, which is required for the Transporter's IP address communication
* Open Port `443` (outbound), which is required for the Broker VM to pull data from your version control system (VCS)

[/only]

[only DSPM]

* Permissions: To configure and manage Transporter applet settings, you must have permissions to manage Broker Service configurations (such as an Instance Administrator)
* [Set up and configure Broker VM](../../../configure-cortex-xsiam/data-management/broker-vm/set-up-and-configure-broker-vm.md)
* Custom CA certificate: If your services use a custom or self-signed Certificate Authority (CA), you must upload a CA certificate bundle (intermediate and root CA) to the Broker VM Trusted CA Certificate setting. The Transporter applet has no CA certificate setting of its own. See [Configure the Broker VM settings](../../../configure-cortex-xsiam/data-management/broker-vm/set-up-and-configure-broker-vm.md)
* Confirm that your Broker is v 28 or above
* Whitelist IP addresses to enable access to Cortex XSIAM resources. The IP addresses for the Transporter are in the Broker VM Resources section of the [Enable access to required PANW resources document](../../../onboard-and-configure/deployment-steps-and-checklist/activate-cortex-cloud/enable-access-to-required-panw-resources.md)
* Open port `4052`, which is required for the Transporter's IP address communication
* Open Port `443` (outbound), which is required for the Broker VM to pull data from your version control system (VCS)

[/only]

**License**

To gain access to and use the Transporter applet, you must possess one of these license types: Cloud Posture Security or Runtime Management) or Cortex Premium. If you plan to use the Transporter for Code Security scanning, you will also need the Code Security add-on license.

**Warning:**
The Transporter applet is not supported for FedRAMP customers.

## How to activate the Transporter applet

1. Select Settings → Configurations → Broker VMs (under Data Broker.
2. Select the Brokers tab → locate your Broker VM → hover and click + Add under the Apps column → AppSec Transporter.
3. Configure the Transporter connection in the provided fields:

* Transporter Name (required). Requires a unique name as you can integrate multiple applets for different integrations

4. Click **Save**.
5. Verify connectivity: Navigate to the Apps column and verify that your AppSec Transporter applet has been added and displays a connected status.
6. **Next step**: After activating the Transporter, proceed to configure the Transporter applet on your self-managed VCS data source instance. For more information, refer to [Set up a Transporter on your VCS](../../../application-security/onboard-data-sources/transporter-over-broker-vm/set-up-a-transporter-on-your-vcs.md).

## Manage Transporter applets

To manage Transporter applet configurations, disable connections, or deactivate an applet, navigate to the Broker VMs page. From there, select your Appsec Transporter under the App column.

* **Edit applet configurations**: Select the Appsec Transporter under the App column → Configure. You are redirected to the Transporter applet settings to manage its configurations
* **Disable applet connection for a single integration**:
  1. Select the Appsec Transporter under the App column → Configure.
  2. On the Transporter applet configurations page, click on the specific Transporter applet → Disable. This disables the specific integration, but it can be re-enabled.
* **Deactivate an applet** (all connections): Select the Appsec Transporter under the App column → Deactivate → Confirm when prompted All existing connections are deleted but their configurations are saved in the database. When adding a new connection, you'll be prompted if you want to reuse previous configurations.
