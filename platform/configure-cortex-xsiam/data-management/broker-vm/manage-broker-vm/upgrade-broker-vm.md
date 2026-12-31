# Upgrade Broker VM
> Upgrade a Broker VM that supports Cortex data collection.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
Topics: data-ingestion
src: cortex-xsiam/configure-cortex-xsiam/data-management/broker-vm/manage-broker-vm/upgrade-broker-vm, cortex-xdr/configure-cortex-xdr/data-management/broker-vm/manage-broker-vm/upgrade-broker-vm, cortex-cloud-posture-management/data-management/broker-vm/manage-broker-vm/upgrade-broker-vm, cortex-cloud-runtime-security/data-management/broker-vm/manage-broker-vm/upgrade-broker-vm, data-security-documentation/data-management/broker-vm/manage-broker-vm/upgrade-broker-vm

Learn more about upgrading the Broker VM from the Cortex management console.

[only XSIAM]

If your Broker VM was deployed using an image downloaded before February 22, 2026 (running Ubuntu 20.04 or earlier), you must reinstall the broker with a new image (running Debian 13 or later) before you can upgrade to the latest version. For more information, see [Learn more about migrating to the latest broker VM image](../../../../migrating-to-a-new-broker-vm-image/migrating-to-a-new-broker-vm-image.md).

[/only]

[only XDR]

If your Broker VM was deployed using an image downloaded before February 22, 2026 (running Ubuntu 20.04 or earlier), you must reinstall the broker with a new image (running Debian 13 or later) before you can upgrade to the latest version. For more information, see [Learn more about migrating to the latest Broker VM image](../../../../migrating-to-a-new-broker-vm-image/migrating-to-a-new-broker-vm-image.md).

[/only]

[only CLOUD-PM]

If your Broker VM was deployed using an image downloaded before February 22, 2026 (running Ubuntu 20.04 or earlier), you must reinstall the broker with a new image (running Debian 13 or later) before you can upgrade to the latest version. For more information, see Migrating to a New Broker VM Image.

[/only]

[only CLOUD-RT DSPM]

If your Broker VM was deployed using an image downloaded before February 22, 2026 (running Ubuntu 20.04 or earlier), you must reinstall the broker with a new image (running Debian 13 or later) before you can upgrade to the latest version. For more information, see [Migrating to a New Broker VM Image](../../../../migrating-to-a-new-broker-vm-image/migrating-to-a-new-broker-vm-image.md).

[/only]

1. Select Settings → Configurations → Data Broker → Broker VMs.
2. In either the Brokers or Clusters tab, locate your Broker VM, right-click, and select Upgrade Broker version. Upgrading your Broker VM takes approximately 5 minutes.

**Warning:**
#### Important

After a Broker VM upgrade, your broker may require a reboot to finish installing important updates. A notification about this will be sent to your Cortex console Notification Center.
