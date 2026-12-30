# Set up Broker VM on KVM using Ubuntu

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Data management > Broker VM > Set up and configure Broker VM > Broker VM image installations > Set up Broker VM on KVM using Ubuntu
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/data-management/broker-vm/set-up-and-configure-broker-vm/broker-vm-image-installations/set-up-broker-vm-on-kvm-using-ubuntu
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/data-management/broker-vm/set-up-and-configure-broker-vm/broker-vm-image-installations/set-up-broker-vm-on-kvm-using-ubuntu
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/data-management/broker-vm/set-up-and-configure-broker-vm/broker-vm-image-installations/set-up-broker-vm-on-kvm-using-ubuntu
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/data-management/broker-vm/set-up-and-configure-broker-vm/broker-vm-image-installations/set-up-broker-vm-on-kvm-using-ubuntu
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/data-management/broker-vm/set-up-and-configure-broker-vm/broker-vm-image-installations/set-up-broker-vm-on-kvm-using-ubuntu
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam, data-ingestion
Summary: Deploy a Cortex XSIAM Broker VM on Ubuntu with KVM.

Learn set up your Cortex XSIAM Broker virtual machine (VM) on a KVM using Ubuntu.

After you download your Cortex XSIAM Broker virtual machine (VM) QCOW2 image, you need to upload it to a kernel-based Virtual Machine (KVM). The instructions below provide an example of doing this on the latest Ubuntu.

> **Note:** #### Prerequisite
>
> **Note:** Download a Cortex XSIAM Broker VM QCOW2 image. For more information, see the virtual machine compatibility requirements in [Set up and configure Broker VM](../../set-up-and-configure-broker-vm.md).

1. Open KVM on Ubuntu.
2. Click the **New VM** icon.
3. Complete the new virtual machine wizard:
   1. In **Step 1**, select **Import existing disk image**. Click **Forward**.
   2. In **Step 2**, configure the storage:
      * Browse to the downloaded QCOW2 image.
      * Click **Browse Local**, select the image, then click **Open**.
      * Leave **OS type** and **Version** set to **Generic**.
      * Click **Forward**.
   3. In **Step 3**, specify these resources:
      * **Memory (RAM):** `8192` MB (8 GB)
      * **CPUs:** `4`
      * Click **Forward**.
   4. In **Step 4**, enter a name for the VM.
4. Click **Finish**. The VM is listed and ready to use.
