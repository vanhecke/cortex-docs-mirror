# Learn more about migrating to the latest Broker VM image
> Migrate to the latest Broker VM image installed with Debian 13 in Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT
src: cortex-xsiam/migrating-to-a-new-broker-vm-image/migrating-to-a-new-broker-vm-image, cortex-xdr/migrate-to-a-new-broker-vm-image/migrating-to-a-new-broker-vm-image, cortex-cloud-posture-management/migrate-to-a-new-broker-vm-image/migrating-to-a-new-broker-vm-image, cortex-cloud-runtime-security/migrate-to-a-new-broker-vm-image/migrating-to-a-new-broker-vm-image

Following is the recommended process for migrating to the latest Broker VM image installed with Debian 13. This process ensures that you can upgrade to the latest supported Broker VM versions and continue to benefit from new features.

These procedures are recommended for all brokers that were deployed with a Broker VM image, downloaded prior to February 22, 2026 (installed with Ubuntu 20.04 or earlier).

**Warning:**
#### Important

When a new Broker VM boots for the first time, it performs initial setup operations, which must complete successfully. Disturbing these operations by performing actions like taking a snapshot, hard resetting, or cloning the machine during this period can cause unrecoverable malfunctions. This process typically takes a few minutes to finish.

* **Do not perform a clone or snapshot while the machine is powered ON**.
* **If you need to shut down the Broker VM, ensure you do so gracefully** using the **Shutdown** option from the Cortex dashboard or the **Reset** option in the Broker VM TUI (administration console).
