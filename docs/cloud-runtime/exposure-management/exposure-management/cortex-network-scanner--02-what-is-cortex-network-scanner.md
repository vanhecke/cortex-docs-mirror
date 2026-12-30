# Cortex Network Scanner

Path: Cortex Cloud Runtime Security > Exposure Management > Cortex Network Scanner
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/exposure-management/exposure-management/cortex-network-scanner
Products: exposure-management, cortex-cloud, cortex-cloud-runtime
Summary: Deploy Cortex Network Scanner to discover assets, assess vulnerabilities, and investigate issues.
Part: 2 of 4
## **What is Cortex Network Scanner?**

The Cortex Network Scanner, a key component of the Exposure Management portfolio, is a robust tool for internal network vulnerability assessment. The scanner efficiently identifies live hosts and vulnerabilities using various methods, including remote and authenticated local checks. Distributed as a Broker VM applet, it integrates seamlessly into your existing infrastructure.

Cortex Network Scanner provides the following key capabilities:

*   **Asset discovery**

    Cortex Network Scanner identifies responsive hosts within a specified IP range, covering both on-premises and cloud-hosted assets.
*   **Vulnerability scanning**

    Cortex Network Scanner supports authenticated and non-authenticated scanning:

    * **Non-authenticated scans** use various vulnerability tests to detect vulnerabilities in the target system based on system responses without requiring credentials, including sending tailored packets to target hosts.
    * **Authenticated** scans use the supplied credentials to authenticate into a target host and identify vulnerabilities by performing deeper tests, including detailed software enumeration and service detection.
* **Customizable and targeted scanning options**
  * Select from different scan profiles for quick turnaround or deeper assessments.
  * Specify different network configurations to adapt to different environments, such as alive test methods, ports to scan, schedules, and performance settings.
  * Scan for specific vulnerabilities quickly across your asset inventory.
*   **Multi-scanner support to distribute scan loads across multiple scanners**

    Reduce the amount of time it takes to complete large network scans by assigning multiple scanners to the task.
*   **Integration with the Cortex Cloud Runtime inventory and vulnerability management**

    Scan results are seamlessly integrated into the inventory and vulnerability management views in Cortex Cloud Runtime, providing a centralized view of all discovered assets, vulnerabilities, and issues.
*   **Credential test scans**

    Check the credentials for service accounts before launching full-scale authenticated scan.

## **Get started with Cortex Network Scanner**

To set up and configure Cortex Network Scanner for the first time, perform the following tasks.

1. Review the [Deployment recommendations](#deployment-recommendations) and complete any prerequisites.
2. [Deploy a Broker VM](../../data-management/broker-vm/set-up-and-configure-broker-vm.md)
3.  Activate Cortex Network Scanner

    Cortex Network Scanner is distributed as an applet on a Cortex Broker VM. Follow the instructions [to activate Cortex Network Scanner](#activate-cortex-network-scanner) on the Broker VM.
4. [Add a network](#add-a-network) (Optional)
5. [Define target groups](#define-target-groups) (Optional)
6. Add credentials for authenticated scans (Optional)
7. [Create a new scan](#create-a-network-scan)

After completing these set-up and configuration tasks, you can and view issues and findings from scans and manage scans.

### **Deployment recommendations**

#### **Broker VM recommendations**

Network vulnerability scanning is a resource-intensive task. To ensure optimal and consistent scan performance, we recommend the following minimal configuration for Broker VM:

* **Minimum:** 4 CPU cores and 16Gb of RAM
* **Recommended:** 8 CPU cores and 16Gb RAM

We recommend deploying a dedicated Broker VM for the Cortex Network Scanner with no other applets running, though this is not a strict technical limitation. If you plan to run other applets on the same Broker VM alongside the scanner, we recommend configuring the VM with more than 16 GB of RAM.

> **Note:** ### Note
>
> **Note:** The Cortex Network Scanner applet is not supported in High Availability (HA) cluster configurations.
>
> **Note:** The Cortex Network Scanner applet is supported for FedRAMP customers.

#### **Firewall and other security control recommendations**

The Cortex Network Scanner uses various methods to actively detect, probe and assess detected services on all or most TCP and UDP ports. The nature of vulnerability scanning conflicts with security controls such as firewalls and IPS that are meant to block such activity. When deploying Broker VMs that run the Cortex Network Scanner (further - Scanners), we recommend taking one or both of the following actions:

* \[Recommended] Deploy scanners strategically within each target security zone or segment (e.g., firewall-configured segments). This ensures scanner traffic remains local to the segment and avoids crossing the firewall or other network security device.
* Configure security policy rules on the firewall and other network security controls that prevent the blocking of traffic from Cortex Network Scanner. Follow the guidelines for your security controls and keep rules as narrow as possible. For Palo Alto Networks NGFW, you must allow traffic from the scanner to the target, using “`Application”` (App-ID) and “`Service`” (port) set to “`any`”.

#### **Authenticated scan recommendations**

Authenticated scans can collect more detailed information about target assets, and detect vulnerabilities that are not detectable with purely remote non-authenticated scans. If credentials are provided for the authenticated scan, the Cortex Network Scanner will attempt to login into the target machines using the provided account.

To set up a successful authenticated scan:

* Provide correct credentials for SMB (Windows-bases systems) and SSH service (Unix-based systems).
* Make sure related traffic (SMB or SSH) is allowed from the scanner to the target host.
* Configure the account with permissions that allow remote logins.

See [Add credentials for authenticated scans](#add-credentials-for-authenticated-scans) for more information about setting up authenticated scans.

#### **Preventing false-positive Cortex XDR alerts**

Some scanning activity (e.g. open port enumeration or local checks with authenticated scans) can trigger alerts on endpoint protection solutions, such as Cortex XDR. That is expected because the same techniques are used by the attackers. To avoid causing false positive alerts, be sure to add scanner source IP addresses into the exclusions.

#### **Recommendations for Windows-based hosts**

To ensure successful scans on Windows-based hosts, configure the following services and registry settings:

*   Under Services, enable the Remote Registry on startup.

    [image: remote-registry.png]
*   Create a service account and add it to the **Administrators** group.

    [image: service-account-admin.png]
*   Navigate to the active network connection under **Ethernet Properties** → **Networking** and make sure **File and Printer Sharing for Microsoft Networks** is enabled.

    [image: file-printer-sharing.png]
*   If not part of a Windows domain, In the registry (regedit.exe), check that DWORD LocalAccountTokenFilterPolicy is set to 1.

    Set-ItemProperty -Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\ -Name 'LocalAccountTokenFilterPolicy' -Value 1

    [image: Set_Item_Property.png]

Configure the following Windows Firewall settings:

* Make sure ports 149, 445, and other services you want to scan are allowed in the firewall rules.

### **Activate Cortex Network Scanner**

The Cortex Network Scanner identifies and analyzes devices, services, and vulnerabilities in your internal network. It discovers responsive hosts within specified IP ranges, including on-premises and cloud environments. The scanner supports both non-authenticated and authenticated vulnerability scanning, with authenticated scans providing deeper insights through credential-based access. Scan results are seamlessly integrated into the inventory and vulnerability management views in Cortex Cloud Runtime, providing a centralized view of all discovered assets, vulnerabilities, and issues.

Cortex Network Scanner is installed as an applet on a Broker VM.

> **Note:** ### Notice
>
> **Note:** This feature is included with the Exposure Management add-on license.

> **Note:** ### Important
>
> **Note:** The Cortex Network Scanner applet is supported for FedRAMP customers.
>
> **Note:** Cortex Network Scanner does not support high availability (HA) Broker VM configuration.

> **Warning:** ### Prerequisites
>
> **Warning:** * Review the Cortex Network Scanner [deployment recommendations](#deployment-recommendations) and complete any prerequisites.
> * [Set up and configure Broker VM](../../data-management/broker-vm/set-up-and-configure-broker-vm.md)

#### How to activate Cortex Network Scanner

1. Navigate to **Settings** → **Configurations** → **Data Broker** → **Broker VMs**.
2. Right click the Broker VM, and select **Add App** → **Network Scanner**.
3.  After the applet has installed, the scanner should automatically connect to the tenant. If the connection is successful, you’ll see a green dot next to **Network Scanner** in the Apps column of the Broker VMs table.

    A red dot indicates that an error occurred and the scanner is not connected.

    [image: broker-vms-list.png]
4. (Optional) Click on the network scanner in the table to display details about the scanner or to deactivate it.
5.  Validate the installation. Navigate to **Modules** → **Vulnerability & Exposure Management** → **Network Scanners** → **Network Scanners** and find your new scanner in the list.

    The **Network Scanners** page displays all your deployed and configured scanners, along with additional details about each of them.

    [image: network-scanners.png]

After setting up a Broker VM and activating Cortex Network Scanner, refer to [Get started with Cortex Network Scanner](#get-started-with-cortex-network-scanner) for information about adding networks, adding credentials for authenticated scans, and configuring scans.

## **Add a network**

When performing scans, Cortex Network Scanner primarily operates at the IP level, identifying assets as IP hosts. This means it recognizes and interacts with devices based on their unique IP addresses within the scanned network.

In certain environments, you might encounter overlapping or duplicate private IP ranges. For example, your New York and London branch offices could both be using the private network 172.16.1.0/20. If both offices are located behind Network Address Translation (NAT), a server in London and an employee's laptop in New York can legitimately have the same IP address (e.g., 172.16.1.100) without causing conflicts in their respective local networks. This is because NAT translates these private IP addresses to unique public IP addresses when they communicate outside their local network, effectively isolating the private IP spaces.

However, the scan results from the scans are being aggregated at the asset level, taking into the account that the same host can have multiple IP addresses or change the IP address during the asset’s lifecycle. To avoid confusion and mixing up the scan results at the asset level, you can configure a separate network for each location.

You can also add networks for better scan organization.

How to add a network

1. Navigate to **Settings** → **Configurations** → **Network Scanning** → **Networks** and click **+ Add Network**.
2. Enter a **Name** and **Description**.

After you've added a network, you can specify that network when configuring a scan.

## **Define target groups**

Cortex Network Scanner _target groups_ help you collate a list of hosts to be scanned. Each target group contains a mandatory list of IP addresses, IP ranges, subnets, and hostnames to be scanned, and an optional list of IPs, ranges, subnets, or hostnames to be excluded from scans.

Target group definitions are saved, so you can reuse them in multiple scans and review, edit, and delete them as needed. You can create up to 100 target groups, with each one able to include up to 10,000 individual IP addresses, IP ranges, and hostnames.

Create target groups to streamline network scanning configuration by selecting and reusing target definitions. Another benefit is that the target group's name is added as a tag to the asset's definition, so you can find, sort, filter, and create asset groups based on the target group. Target group tags will not overwrite existing tags.

How to define target groups

1.  Navigate to **Settings** → **Configurations** → **Network Scanning** → **Target Group Management**.

    The **Target Group Management** page lists all of your saved Target Groups.
2. Click **+ Add Target Group**.
3. Provide information in the following fields:
   1. **Name**: Provide a descriptive name for the Target Group.
   2. **Description**: (Optional) Enter a description.
   3.  **Add or Upload Targets**: Enter the targets to be scanned as a comma-separated list. Targets can be IP addresses, IP ranges, CIDR ranges, or hostnames. You can also add targets by uploading a .csv file.

       The Cortex Network Scanner will use the DNS server configured in the network settings of the Broker VM for hostname resolution.
   4. **Exclude Targets**: (Optional) Enter the targets to be excluded.
4.  Click **Save Target.**

    Your Target Group will appear in the list on the **Target Group Management** page.

You can edit or delete target groups by right-clicking on the target group and selecting **Edit Target** or **Delete**.

### **Auto tag discovered assets**

Leverage Network Scanner target groups to automatically tag discovered assets. You can use these tags to quickly filter assets, or create Asset Groups to narrow down Finding and Issues results to a specific scan job or asset group.

### How to add a target group

1. **Create a Target Group**: Navigate to **Settings** → **Configurations** → **Network Scanning** → **Target Group Management** and select **Add Target Group**. Enter the IP ranges, individual IPs, or hostnames you want to scan, along with any necessary exclusions.
2. Enter the IP ranges, individual IPs, or hostnames you want to scan, along with any necessary exclusions.
3. **Configure the Scan**: During scan configuration, select your Target Group from the dropdown menu, then launch or schedule the scan.
4.  **Verify Asset Tags**: After the scan completes, all observed assets will automatically receive an asset tag. The tag follows this pattern:

    * Key: _network_scanner.target.%Target_Group_Name% (where %Target_Group_Name%_ is the name of the target group assigned to the scan).
    * Value: true

    [image: asset-tags.png]
5. **Create a Dynamic Asset Group**: You can use this tag to filter assets or create a dynamic Asset Group.
   1. Go to InventoryAsset Groups.Click **Add Group**.
   2. In the filter menu, select **Tags** and copy your tag key into the relevant field.
   3. Set the value to **True**.
   4. The Asset Group will automatically select all assets that have this tag, including those discovered in future scans.
6. **Filter Results**: You can now use your new Asset Group to filter Issues and Findings within Posture Management.

