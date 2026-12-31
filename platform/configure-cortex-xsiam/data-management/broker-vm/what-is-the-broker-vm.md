# What is the Broker VM?
> Learn how Broker VM securely connects data sources to Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM
Topics: data-ingestion
src: cortex-xsiam/configure-cortex-xsiam/data-management/broker-vm/what-is-the-broker-vm, cortex-xdr/configure-cortex-xdr/data-management/broker-vm/what-is-the-broker-vm, cortex-cloud-posture-management/data-management/broker-vm/what-is-the-broker-vm, cortex-cloud-runtime-security/data-management/broker-vm/what-is-the-broker-vm, data-security-documentation/data-management/broker-vm/what-is-the-broker-vm

The Palo Alto Networks Broker VM is a secured virtual machine, integrated with Cortex, that bridges your network and Cortex. By setting up the Broker VM, you establish a secure connection in which you can route your endpoints, collect logs, and forward logs and files for analysis.

Cortex can leverage the Broker VM to run different services separately using the same Palo Alto Networks authentication. After you complete the initial setup, the Broker VM automatically receives updates and enhancements from Cortex, providing you with new capabilities without having to install a new VM or manually update the existing VM.

**Note:**
The Broker VM is a closed, hardened appliance. To maintain its security integrity and performance standards, third-party agents cannot be installed on the Broker VM.

According to your Cortex license, the following figure illustrates the different Broker VM features that could be available on your organization side:
