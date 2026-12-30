# Cortex Network Scanner

Path: Cortex XSIAM Documentation > Detect, Investigate, and respond to threats > Exposure management > Cortex Network Scanner
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/exposure-management/cortex-network-scanner
Products: cortex-xsiam, exposure-management
Summary: Deploy Cortex XSIAM Network Scanner to discover assets, assess vulnerabilities, and investigate issues.
Part: 5 of 5
## Investigate scan history

The **Scan History** details view provides an extended, detailed view of network scan outcomes to help you validate recent scanning activity, host behavior, and credential use.

Follow the steps below to access Scan History details:

1. Navigate to **Scan Management > Scan History**.
2. In the Scan History table, locate the specific scan run you wish to investigate.
3. Click on the entry (row) to open the side panel.

<figure><figcaption></figcaption></figure>

The following table outlines key areas of the UI:

- Scan Details and Configuration: **Scan Definition Name**: The name of the scan profile.
- Scan Details and Configuration: **Type**: Indicates if it was a Discovery or Vulnerability scan.
- Scan Details and Configuration: **Target Configuration**: Displays the IP ranges, Asset Groups, or Target Names included.
- Scan Details and Configuration: **Credentials**: Lists which credential sets were applied to the scan for authenticated testing.
- Scan Details and Configuration: **Scanners**: Shows which scanners were used (including "Auto" if automatic selection was enabled).
- Status and Performance: **Detailed Status**: Current state (e.g., In Progress, Finished).
- Status and Performance: **Timing**: Precise Started at and Finished at timestamps, along with the total Duration.
- Status and Performance: **Trigger**: Identifies if the scan was an On Demand (manual) trigger or part of a Scheduled run.
- Discovery Results and Troubleshooting: **Total IPs in Target**: The number of potential hosts the scanner attempted to reach.
- Discovery Results and Troubleshooting: **Completed Hosts**: The number of hosts successfully processed.
- Discovery Results and Troubleshooting: **Findings Created:** The number of new vulnerabilities or assets identified during this specific run.
- Alive Hosts Table: Authentication Result: Displays Success or Unsuccessful for each host, along with the specific credential name used. This is vital for identifying where credential permissions might be failing.
- Data Export: Click the Export button in the side panel.
- Data Export: The data (including detection and authentication status) will be downloaded in TSV format.
