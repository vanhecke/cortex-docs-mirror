# Collect Broker VM Logs
> Collect Broker VM logs for Cortex troubleshooting.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
Topics: data-ingestion
src: cortex-xsiam/configure-cortex-xsiam/data-management/broker-vm/manage-broker-vm/collect-broker-vm-logs, cortex-xdr/configure-cortex-xdr/data-management/broker-vm/manage-broker-vm/collect-broker-vm-logs, cortex-cloud-posture-management/data-management/broker-vm/manage-broker-vm/collect-broker-vm-logs, cortex-cloud-runtime-security/data-management/broker-vm/manage-broker-vm/collect-broker-vm-logs, data-security-documentation/data-management/broker-vm/manage-broker-vm/collect-broker-vm-logs

Learn more about collecting logs from a Broker VM to review them as part of an investigation.

Cortex enables you to collect your Broker VM logs directly from the Cortex management console.

You can collect logs by either regenerating the most up-to-date logs and downloading them once they are ready, or downloading the current logs from the last creation date reflected in the TIMESTAMP.

1. Select Settings → Configurations → Data Broker → Broker VMs to view the Broker VMs table in the Brokers tab.
2. Locate your Broker VM, right-click and select either Generate New Logs or Download Logs ().

**Note:**
The Download Logs () is only displayed when you’ve downloaded your logs previously using Generate New Logs. Logs are generated automatically, but can take up to a few minutes depending on the size of the logs.
