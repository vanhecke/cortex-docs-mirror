# Activate Transporter

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Generic on-premise data collectors > Broker VM data collector applets > Activate Transporter
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/generic-on-premise-data-collectors/broker-vm-data-collector-applets/activate-transporter
Products: cortex-xsiam
Summary: Configure Transporter applet for Cortex XSIAM.
## **Activate Transporter**

> **Note:** ### Notice
>
> **Note:** This feature is included with a Cloud Runtime Security, Cloud Posture Security, or Cortex XSIAM Premium license. If you plan to use the Transporter for Code Security scanning, you will also need the Code Security add-on license.

The Transporter over Broker VM enables secure communication between your self-hosted Version Control Systems (VCS) and Cortex XSIAM. This solution addresses the need for secure code scanning without exposing your internal network to the cloud.

> **Warning:** ### Prerequisites
>
> **Warning:** * **Permissions**: To configure and manage Transporter applet settings, you must have permissions to manage **Broker Service** configurations (such as an **Instance Administrator**)
> * [Set up and configure Broker VM](../../../data-management/broker-vm/set-up-and-configure-broker-vm.md)
> **Warning:** * **Custom CA certificate**: If your services use a custom or self-signed Certificate Authority (CA), you must upload a CA certificate bundle (intermediate and root CA) to the Broker VM **Trusted CA Certificate** setting. The Transporter applet has no CA certificate setting of its own. See [Configure the Broker VM settings](../../../data-management/broker-vm/set-up-and-configure-broker-vm.md)
> * Confirm that your Broker is v 28 or above
> **Warning:** * Whitelist IP addresses to enable access to Cortex XSIAM resources. The IP addresses for the Transporter are in the Broker VM Resources section of the [Enable access to required PANW resources](../../../../onboard-cortex-xsiam/deployment-steps/activate-cortex-xsiam/enable-access-to-required-panw-resources.md) document
> * Open port `4052`, which is required for the Transporter's IP address communication
> **Warning:** * Open Port `443` (outbound), which is required for the Broker VM to pull data from your version control system (VCS)

> **Warning:** ### Warning
>
> **Warning:** The Transporter applet is not supported for FedRAMP customers.

### **How to activate the Transporter applet**

1. Select Settings → Configurations → Broker VMs (under Data Broker.
2. **Select the Brokers tab** → **locate your Broker VM** → **hover and click + Add under the Apps column** → **AppSec Transporter**.
3. Configure the Transporter connection in the provided fields:
   * **Transporter Name** (required). Requires a unique name as you can integrate multiple applets for different integrations
4. Click Save.
5. Verify connectivity: Navigate to the **Apps** column and verify that your **AppSec Transporter** applet has been added and displays a connected status.
6.  **Next step**: After activating the Transporter, proceed to configure the Transporter applet on your self-managed VCS data source instance.

    For more information, refer to Set up a Transporter on your VCS.

### **Manage Transporter applets**

To manage Transporter applet configurations, disable connections, or deactivate an applet, navigate to the Broker VMs page. From there, select your **Appsec Transporter** under the App column.

* **Edit applet configurations**: **Select the Appsec Transporter under the App column** → **Configure**. You are redirected to the Transporter applet settings to manage its configurations
* **Disable applet connection for a single integration**:
  1. **Select the Appsec Transporter under the App column** → **Configure**.
  2.  On the Transporter applet configurations page, **click on the specific Transporter applet** → **Disable**.

      This disables the specific integration, but it can be re-enabled.
*   **Deactivate an applet** (all connections): **Select the Appsec Transporter under the App column** → **Deactivate** → **Confirm when prompted**

    All existing connections are deleted, but their configurations are saved in the database. When adding a new connection, you'll be prompted if you want to reuse previous configurations.
