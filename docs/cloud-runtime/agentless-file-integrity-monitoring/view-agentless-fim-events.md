# View agentless FIM events

Path: Cortex Cloud Runtime Security > Agentless file integrity monitoring > View agentless FIM events
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/agentless-file-integrity-monitoring/view-agentless-fim-events
Products: cortex-cloud, cortex-cloud-runtime
Summary: View the file and directory changes that agentless file integrity monitoring detects on your cloud VMs.
Agentless FIM events show the file and directory changes that it detects between two scans of a cloud VM. Review agentless FIM events to investigate unexpected changes to sensitive files.

> **Note:** **Note:**
>
> **Note:** Keep the following points in mind when reviewing agentless FIM events:
>
> **Note:** * The event time indicates when the scan detected the change, not when the file changed.
> * If a file changes multiple times between two scans, agentless FIM reports the changes as a single event.
> **Note:** * If a file is created and deleted between two scans, agentless FIM doesn't detect the change.

You can view agentless FIM information in the following places:

* [Agentless](#how-to-view-agentless-fim-events-on-the-events-page) tab to investigate individual file changes.
* [FIM Events Detected](#how-to-view-agentless-fim-events-from-the-asset-inventory) to identify VMs with file changes and open the **Agentless** tab.
* [Agentless FIM finding](#how-to-view-the-agentless-fim-findings-for-a-vm) to ​​track file changes for a VM together with its other findings.

### Prerequisites for viewing agentless FIM events

Before you view agentless FIM events, make sure that you have the following:

* A Cortex Cloud role with the **Device Control: View** permission.
* At least one active agentless FIM policy.
* At least two completed scans of the VM. The first scan records only the baseline.

### How to view agentless FIM events on the Events page

The **Agentless** tab on the **Events** page provides a detailed view of agentless FIM events and lists the file changes detected by agentless FIM.

**Events** are read-only. You cannot select an event or open its details. The table displays one row for each detected file change and includes the full file path, SHA-256 hash, and VM details.

To view agentless FIM events on the **Events** page, do the following:

1. Select **Inventory** → **Endpoints** → **File Integrity Monitoring** → **Events**.
2. Select the **Agentless** tab.
3. (Optional) To filter the events, use the filter on any column except **Time**. To show or hide rows with a specific value, right-click a cell.
4. (Optional) To sort the events, click a column header.

<figure>[image: Agentless tab under File Integrity Monitoring Events page]<figcaption></figcaption></figure>

### How to view agentless FIM events from the asset inventory [](#how-to-view-agentless-fim-events-from-the-asset-inventory)

When agentless FIM detects events on a VM, the VM shows the **FIM Events Detected** indicator in the asset inventory. To open the agentless FIM events from the asset inventory, do the following:

1. Select **Inventory** → **All Assets**.
2. Select the VM.
3. On the **Overview** tab of the side panel, under **Insights**, select **FIM Events Detected**. The side panel closes, and the **Agentless** tab opens.
4. On the **Agentless** tab, filter the table by **Asset Name** or **Hostname** to show the events for the VM.

> **Note:** **Note:** Selecting **FIM Events Detected** opens the full list of agentless FIM events. The list isn't filtered to the VM automatically.

<figure>[image: Insights  - FIM Events Detected on asset inventory card.]<figcaption></figcaption></figure>

### How to view the agentless FIM findings for a VM [](#how-to-view-the-agentless-fim-findings-for-a-vm)

Agentless FIM creates a finding for each VM where it detects file changes. To view the agentless FIM finding for a VM, do the following:

1. Select **Inventory** → **All Assets**.
2. Select the VM.
3. On the **Overview** tab of the side panel, click the findings count. The **Findings** page opens in a new browser tab, filtered to the VM.
4. Set the **Name** filter to **FIM events detected on Workload** and **Category** filter to **Data**.
5. Select the row for which you want to see the FIM events. A **FIM events detected on Workload** side panel opens.

The side panel shows the description of the finding and a summary of the number of events, the number of changed files and the event types. The finding doesn't include file paths. To see the file paths, view the events on the **Agentless** tab.

<figure><figcaption></figcaption></figure>

You can also use XQL query to view FIM events.

1. Go to **Investigation & Response** → **XQL Search**
2. Run the following query:

```
dataset = asset_inventory | filter xdm.asset.insights.has_fim_events = true
```

#### Next steps after viewing agentless FIM events

* To change the files and directories that agentless FIM monitors, edit the rule groups in **Inventory** → **Endpoints** → **File Integrity Monitoring** → **Rule Groups**.
* To investigate a VM with unexpected changes, review the findings for the VM. See [Review findings](https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/review-findings).
