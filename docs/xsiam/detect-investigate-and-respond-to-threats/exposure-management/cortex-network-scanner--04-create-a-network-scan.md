# Cortex Network Scanner

Path: Cortex XSIAM Documentation > Detect, Investigate, and respond to threats > Exposure management > Cortex Network Scanner
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/exposure-management/cortex-network-scanner
Products: cortex-xsiam, exposure-management
Summary: Deploy Cortex XSIAM Network Scanner to discover assets, assess vulnerabilities, and investigate issues.
Part: 4 of 5
## **Create a network scan**

Cortex XSIAM uses the Network Scanner to identify active hosts, services, and vulnerabilities within your internal network (on-premises and cloud). After installing Cortex Network Scanner, you can create one or more scans that you schedule to run periodically or run on demand. Learn more about scan templates, the steps to create and schedule a scan, and the advanced scan settings.

[image: scan-templates.png]

1.  **Prerequisites and Setup**

    Before creating a scan, ensure the appropriate components are configured based on your scan type:

    * **For Network Scans** :
      * Broker VM & Applet: A Broker VM must be active with the Network Scanner applet installed and connected indicated by a green status dot in **Settings** → **Configurations** → **Data Broker** → **Broker VMs**.
    * **Optional**:
      * Target Groups: Create reusable groups of IP addresses or hostnames.
      * Credentials: Save SSH (Unix) or SMB (Windows) credentials in Settings+Configurations+General+Credentials.
2.  **Scan Creation Wizard**

    To begin, navigate to Modules+Vulnerability & Exposure Management+Scan Management and click **+ Create Scan**. Select a template based on your objective:

    * **Discovery Scan**: Identifies active hosts and gathers high-level OS information.
    * **Vulnerability Scan**: Performs deep inspection of services to identify known CVEs and security weaknesses.
    * **Focused Vulnerability Scan**: Targets specific vulnerabilities, including emerging threats and zero-day vulnerabilities (ideal for verifying patches or high-priority CVEs).
    * **Policy Audit Scan**: Helps you check if a specified Asset Group is in compliance with selected policies and standards. CIS Microsoft Windows 11 Enterprise Benchmark, Microsoft Windows Server 2022 Benchmark, Debian, and Ubuntu are currently supported

    1.  **General Configuration**

        Configure the basic identity and timing for the scan:

        * **Name & Description**: Provide a unique identifier and optional context.
        * **Scan Scheduling**:
          * Create and save the scan configuration. To launch a scan, right click on the configured scan and select **Launch Scan**.
          * **Launch Once**: Schedules a single execution at a future date/time.
          * **Recurring (Days of Week/Month)**: Sets a repeating schedule.
          * **Quiet Hours**: Define specific time windows where scanning is paused to prevent interference with business operations.
    2.  **Scope Selection**:

        Define the boundaries of the scan:

        * **Network**: Select the defined network environment to be scanned.
        * **Network Scanner**: Choose one or more Broker VMs to execute the scan. Traffic is distributed across selected scanners; ensure firewall rules allow scanner-to-target traffic.
        * **Inclusions**:
          * **Target Groups**: Select previously configured and saved Targets.
          * **Asset Groups**: Select previously saved **Asset Groups**, managed within the **Asset Inventory** as **Targets** .
          * **Manual Targets**: Directly enter IP addresses, CIDR ranges, or hostnames.
        * **Exclusions**:
          * **Manual Exclusions**: List specific IPs or ranges to skip.
          * **Exclusions override Inclusions**: When enabled, any asset excluded in one group remains excluded even if it appears in another included group.
        * **Saved Credentials**: Select one or more credentials. For security reasons you can add only up to 5 credentials to the scan. The scanner attempts these sequentially on each host until authentication succeeds.
3.  **Scan Performance and Optimization**

    To ensure optimal performance without impacting network stability:

    * Broker VM Resources: Ensure the scanner host has at least 4 CPU cores and 8GB RAM. 8 core CPU and 16 GB RAM is highly recommended for large scale scans
    * Recommended Deployment Strategy: Deploy scanners strategically within target security zones to keep traffic local and avoid crossing firewalls.
    * Firewall Rules: If scanning across network boundaries, allow traffic from the scanner to "Any" application and "Any" service/port on target devices.
    * Windows Targets: Ensure ports 139 and 445 are open for SMB-based authenticated scans.
4.  **Monitoring Results**

    Once a scan is initiated, you can track its progress in the Scans table.

    * Reviewing Issues: Completed scan data is integrated into the **Vulnerability Management** views. Navigate to Vulnerability & Exposure Management → **Issues** to investigate discovered vulnerabilities and unmanaged devices.

### **Advanced Settings**

The following sections describe the advanced scan settings. Most Cortex Network Scanner use cases can use default settings.

**Discovery settings**

- Host Detection Method: ICMP Ping Uses Internet Control Message Protocol (ICMP) echo requests to determine if a host is reachable and responsive on the network.
- TCP-ACK Service Ping Sends TCP ACK packets to specific ports to check for acknowledgment responses, indicating an active host with open ports.
- TCP-SYN Service Ping Initiates a TCP handshake by sending SYN packets to target ports and waits for SYN-ACK responses to identify active hosts.
- ARP Ping Uses ARP requests to directly query the network for active hosts by mapping IP addresses to their corresponding MAC addresses.
 | &gt; **Note:**
&gt; ICMP Ping provides the quickest discovery scan and is good for initial discovery and scoping, however in the modern enterprise environment ICMP response can be blocked by the firewall or endpoint security rules. Using additional methods increases the accuracy of the host discovery, although makes the scan take a longer time. The best approach is to use a combination of several methods to keep the balance between accuracy and speed.
The default setting is ICMP, TCP_ACK, ARP.
 |
| Port List                    | List of ports that will be used to identify alive hosts (changing this setting does not change the ports to be scanned for vulnerabilities).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | The default settings enables discovery scanning on the most commonly responding services.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Order in Which to Scan Hosts | Options are random, reversed, or sequential.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Sequential                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |

**Assessment settings**

**Ports to Scan**
- Description: Choose one one of the pre-defined port lists to scan for vulnerabilities.
- Default: The default is **Common TCP ports, top 100 UDP ports**, which was determined by the Palo Alto Networks security research team.

**Include or Exclude Ports**
- Description: This setting allows you to precisely control which TCP and UDP ports are scanned by either adding them to be included or excluded from your selected port list.
- Default: 
**Inclusion Logic:** If you add a port to the inclusion list that is already present in your selected port list, it will not result in a duplicate entry or change the existing scan behavior for that port.
**Exclusion Precedence:** The exclude option takes precedence. If a port is present in both your selected port list and the "Exclude Port list", it will be excluded from the scan. This ensures that any explicitly excluded port will not be scanned, regardless of its presence in an inclusion list.
 | None                                                                                                                           |
| Non-authenticated Test Only      | When this option is enabled, the scanner will only perform tests that do not require authentication on the target machine. No login attempts will be made whatsoever.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Disabled                                                                                                                       |
| Trust Service Banners            | When selected, the scanner trusts remote host banners and only launches plugins against services they have been designed to check. This default behavior optimizes scanning performance and avoids false positives.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | Selected                                                                                                                       |
| Expand vHosts                    | If selected, the scanner will expand the list of target hosts with values gathered from sources such as reverse-lookup queries and VT checks for SSL/TLS certificates.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | Enabled                                                                                                                        |
| Enable Advanced Windows Scanning | When selected, this option activates an enhanced scanning mode that attempts to start the Remote Registry service and uses WMI for file searches on Windows targets during authenticated scans. This improves vulnerability detection but may lead to alerts or blocks from endpoint protection solutions (e.g., Cortex XDR). Configure necessary exclusions in your endpoint protection policies.                                                                                                                                                                                                                                                                                                                                 | Disabled                                                                                                                       |

**Performance settings**

| Performance setting | Description | Default |
| --- | --- | --- |
| Test Timeout (Seconds) | Timeout per test. | 5 seconds |
| Wait Time Between Requests (Seconds) | Number of seconds the security check will wait before sending another request. | 5 seconds |
| Max Hosts to Test Simultaneously | Maximum number of hosts to test at the same time. This value must be computed given your bandwidth, the number of hosts you want to test, your amount of memory, and the performance of your processors. | 30 |
| Max Simultaneous Tests per Host | The maximum number of tests that will run against each host. Caution: launching too many tests simultaneously could disable the remote host. | 4 |
| Test Result Timeout (Seconds) | Maximum number of seconds for scanner to perform the scan. | 3600 seconds |
| Number of Test Retries After a Timeout | Maximum number of retries after a timeout. | 5 |
| Open Socket Max Attempts | Number of unsuccessful retries to open the socket before setting the port to closed. | 5 |

## **Manage scans**

The **Scan Management page** lists all your configured scans along with important information about each scan, including scan progress. From this page you can perform most scan management operations.

1. Navigate to **Settings** → **Configurations** → **Network Scanners** → **Scan Management**.
2.  Right-click on a scan in the list to perform the following actions:

| Action | Description |
| --- | --- |
| **Launch Scan** | Start the scan. |
Note that scheduled scans start automatically. Manually launching a scan will run it without quiet hour restrictions and will cause it to skip any scheduled scan, if the runtimes overlap.
 |
    | **Edit Scan**           | Modify the scan settings.                                                                                                                                                                                                |
    | **Cancel Scan**         | Cancel an actively running scan. Changes the Scan Progress field to Canceling and then Canceled.                                                                                                                         |
    | **Pause Scan**          | Pause an actively running scan. Changes the Scan Progress field to Pausing and then Paused.                                                                                                                              |
    | **Resume Scan**         | Resume a paused scan.                                                                                                                                                                                                    |
    | **View Rescan History** | View a list of all completed rescans to assess the effectiveness of remediation efforts. You can also download a CSV report scan results here.                                                                           |
    | **Delete Scan**         | Remove scan from scan list.                                                                                                                                                                                              |
3. (Optional) Click on a scan to display the scan history, including the status of every historical scan, whether a scan is currently running and the progress, scan duration, and the number of dead, alive, and completed hosts.

### **Scan Progress values**

The following table explains the Scan Progress field values on the Scan Management page.

| Scan Progress value | Description |
| --- | --- |
| New | Scan has never been run. |
| Completed | The last scan completed successfully. |
| Canceled | The last scan was canceled. |
| Canceling | Scan is in the process of being canceled. |
| Failed | The last scan failed. |
| Paused | The scan was manually paused or automatically paused because of configured quiet hours. |
| Pausing | Scan is in the process of being paused. |

## **View issues triggered by network scanner findings**

Cortex Network Scanner creates findings when it observes CVEs on scanned assets. Cortex XSIAM creates issues if any of those findings match vulnerability issue policies. Cortex Network Scanner findings are part of the overall Cortex XSIAM inventory and vulnerability management views and workflows. Complete the following steps to view issues triggered by network scanner findings:

1. Navigate to **Posture Management** → **Vulnerability Management** → **Vulnerability Issues**.
2. Filter the list of vulnerability issues on **Source = Network Scanner**.

Alternatively, you can also view issues triggered by the Network Scanner from the Findings page, **Posture Management** → **Vulnerability Management** → **Vulnerability Issues** → **All Vulnerability Findings**.When viewing an issue you also have the option to initiate a rescan to evaluate the success of remediation efforts as described below:

1. Navigate to **Posture Management** → **Vulnerability Management** → **Vulnerability Issues**. From the list view, select the issue you wish to rescan.
2.  Right-click on the issue and select **Scan Now** from the drop-down options.

    [image: rescan-1.png]
3. Alternatively, Select **Scan Now** from the options menu to quickly repeat the scan for the already scanned assets. Keep in mind that the rescan option is only available for assets that have already been scanned by the Cortex Network Scanner.
4. On the confirmation modal, select **Scan Now** to initiate the scan. Rescan can take up to a few hours. You will not be able to launch another rescan of the same asset until the previous one is completed or if less than 4 hours passed. You can cancel the ongoing rescan through the Scan History view (see below).
5. Navigate to **Settings** → **Configurations** → **Network Scanners** → **Scan Management** → **Rescan History** to view updated scan history for the scanned asset. You will also receive an email confirmation when the rescan is complete. If the previously detected vulnerability no longer exists, the original issue or finding will be closed.

