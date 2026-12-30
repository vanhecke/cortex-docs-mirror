# Learn more about migrating to the latest Broker VM image

Path: Cortex XSIAM Documentation > Migrating to a new Broker VM image > Learn more about migrating to the latest Broker VM image
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/migrating-to-a-new-broker-vm-image/migrating-to-a-new-broker-vm-image
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/migrate-to-a-new-broker-vm-image/migrating-to-a-new-broker-vm-image
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/migrate-to-a-new-broker-vm-image/migrating-to-a-new-broker-vm-image
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/migrate-to-a-new-broker-vm-image/migrating-to-a-new-broker-vm-image
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Products: cortex-xsiam
Summary: Migrate to the latest Broker VM image installed with Debian 13 in Cortex XSIAM.

Following is the recommended process for migrating to the latest Broker VM image installed with Debian 13. This process ensures that you can upgrade to the latest supported Broker VM versions and continue to benefit from new features.

These procedures are recommended for all brokers that were deployed with a Broker VM image, downloaded prior to February 22, 2026 (installed with Ubuntu 20.04 or earlier).

> **Warning:** #### Important
>
> **Warning:** When a new Broker VM boots for the first time, it performs initial setup operations, which must complete successfully. Disturbing these operations by performing actions like taking a snapshot, hard resetting, or cloning the machine during this period can cause unrecoverable malfunctions. This process typically takes a few minutes to finish.
>
> **Warning:** * **Do not perform a clone or snapshot while the machine is powered ON**.
> * **If you need to shut down the Broker VM, ensure you do so gracefully** using the **Shutdown** option from the Cortex XSIAM dashboard or the **Reset** option in the Broker VM TUI (administration console).
