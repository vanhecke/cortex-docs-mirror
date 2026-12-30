# Troubleshoot Broker VM applet errors

Path: Cortex Cloud Posture Management > Data management > Broker VM > Troubleshoot Broker VM applet errors
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/data-management/broker-vm/troubleshoot-broker-vm-applet-errors
Products: cortex-cloud-posture, cortex-cloud
Summary: Diagnose and resolve Cortex Cloud Posture Management Broker VM data collector applet errors.
Learn more about how to verify the Broker VM applet application, connectivity, and processing errors and troubleshoot.

You can monitor the Broker VM applet status from the Broker VM page in the Apps column. For all Broker VM applets in both the Brokers and Clusters tabs, a status indicator icon indicates whether the applet is connected or has an error. Certain Broker VM applets provide more information to help you troubleshoot by providing specific errors and warnings. For each of these errors and warnings, a different root cause is provided with a recommended action so that you can easily resolve the problem. In addition, you can always monitor your Broker VM application, connectivity, and processing errors for supported applets using the Cortex Query Language (XQL) and the `collection_auditing` dataset.

**Where can I see if I have an issue with a Broker VM applet?**

On the Broker VM page, Broker VM applets with an error status display an error icon in the Apps column in both the Brokers and Clusters tabs. In distinct supported cases, detailed error descriptions are provided for some applets:

* Green (Connected): Indicates the applet has no issues.
* Orange (Warning): Indicates the applet has minor issues, such as processing errors.
* Red (Error): Indicates the applet has application or connectivity errors.

In addition, you can also left-click the applet, to get a brief summary of the applet error or warning.

<details open>

<summary>Where can I trace the status changes of a Broker VM applet?</summary>

Each status change of a supported Broker VM applet is logged in the `collection_auditing` dataset. Querying this dataset can help you see all the connectivity changes of an instance over time, the escalation or recovery of the connectivity status, and the error, warning, and informational messages related to status changes.

You can use the `collection_auditing` dataset to monitor your supported Broker VMs applets. For example, you can then query the `collection_auditing` dataset to understand what error was thrown, and then use the troubleshooting table provided in Understand how to troubleshoot to resolve the problem. Once the problem is resolved, you can ensure the Broker VM applet is active again by querying the `collection_auditing` dataset, or by observing the Connected green status of the applet in the Broker VM page in the Apps column. The example below explains the different status changes on the Local Agent Setting that can be used to help you troubleshoot the applet's connectivity issues.

This example searches for status changes of the Local Agent Settings applet, where the `_broker_device_id` is `LVVTKM6S`:

```
dataset = collection_auditing |filter collector_type = "Local Agent Settings" and _broker_device_id = "LVVTKM6S"
```

#### Output results:

The results indicate that the Local Agent Settings applet was active on Jan 10th 2025 16:25:21. On Jan 18th 2025 11:15:26, this applet had a connectivity error relating to an inaccessible URL, and this issue was resolved on Jan 18th 2025 16:27:26 when the applet was back to an active status.

**Local Agent Settings**
- INSTANCE: LVVTKM6S
- CLASSIFICATION: INFORMATION
- DESCRIPTION: The applet is back to an active status
- _BROKER_DEVICE_ID: LVVTKM6S
- _BROKER_DEVICE_NAME: LVVTKM6S
- _BROKER_IP_ADDRESS: 155.11.23.22
- _TIME: Jan 18th 2025 16:27:26

**Local Agent Settings**
- INSTANCE: LVVTKM6S
- CLASSIFICATION: ERROR
- DESCRIPTION: There is at least one inaccessible url. The broker VM needs to communicate with the same URLs that the agents communicate with.
- _BROKER_DEVICE_ID: LVVTKM6S
- _BROKER_DEVICE_NAME: LVVTKM6S
- _BROKER_IP_ADDRESS: 155.11.23.22
- _TIME: Jan 18th 2025 11:15:26

**Local Agent Settings**
- INSTANCE: LVVTKM6S
- CLASSIFICATION: INFORMATION
- DESCRIPTION: The applet is active
- _BROKER_DEVICE_ID: LVVTKM6S
- _BROKER_DEVICE_NAME: LVVTKM6S
- _BROKER_IP_ADDRESS: 155.11.23.22
- _TIME: Jan 10th 2025 16:25:21

</details>


## Parts

- [Part 2](troubleshoot-broker-vm-applet-errors--02-understand-how-to-troubleshoot.md)
- [Part 3](troubleshoot-broker-vm-applet-errors--03-part-3.md)
