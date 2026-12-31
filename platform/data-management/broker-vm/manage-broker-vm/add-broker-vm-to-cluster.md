# Add Broker VM to cluster
> Add a Cortex Broker VM node to a high availability cluster.
Applies to: CLOUD-PM CLOUD-RT DSPM
Other versions: CLOUD-PM CLOUD-RT DSPM `../broker-vm-high-availability-cluster/manage-broker-vm-clusters/add-broker-vm-to-cluster.md`; XDR `../../../configure-cortex-xdr/data-management/broker-vm/broker-vm-high-availability-cluster/manage-broker-vm-clusters/add-broker-vm-to-cluster.md`; XDR `../../../configure-cortex-xdr/data-management/broker-vm/manage-broker-vm/add-broker-vm-to-cluster.md`; XSIAM `../../../configure-cortex-xsiam/data-management/broker-vm/broker-vm-high-availability-cluster/manage-broker-vm-clusters/add-broker-vm-to-cluster.md`; XSIAM `../../../configure-cortex-xsiam/data-management/broker-vm/manage-broker-vm/add-broker-vm-to-cluster.md`
src: cortex-cloud-posture-management/data-management/broker-vm/manage-broker-vm/add-broker-vm-to-cluster, cortex-cloud-runtime-security/data-management/broker-vm/manage-broker-vm/add-broker-vm-to-cluster, data-security-documentation/data-management/broker-vm/manage-broker-vm/add-broker-vm-to-cluster

Learn more about adding a Broker VM to a high availability cluster.

You can add standalone Broker VMs to a high availability (HA) cluster from either the Brokers tab or Clusters tab.

You can only add a Broker VM to a cluster, when the Broker VM version is 19.0 and later, the STATUS is Connected, and the Broker VM version isn't older than the cluster version.

Once you add a Broker VM to a cluster, the Broker VM becomes a cluster node and is added to the cluster folder in the Clusters tab. If it is the only peer Broker VM in the cluster, it is designated as the Primary node; otherwise, it is designated as a standby node.

1. Select Settings → Configurations → Data Broker → Broker VMs.
2. Add a Broker VM in one of the following tabs:

**Brokers tab**
1) Right-click a standalone Broker VM, and select Add Broker to Cluster.
2) In the Select Cluster field, choose the cluster that you want this Broker VM to be added to.

**Clusters tab**
1. Right-click a cluster node, and select Add Broker to Cluster.
2. In the Select broker field, choose the standalone Broker VM that you want to add to this cluster.

[only CLOUD-PM DSPM]

3. Click Add Broker. Adding a Broker VM to a cluster overrides all previous Broker VM settings and disables all active applets on this Broker VM. When the Broker VM is added to a cluster, the cluster configuration and cluster applet settings propagate to the Broker VM. The state of the applets on the Broker VM is dependent on the applet mode and Broker VM node role in the cluster. When the operation completes, a notification is added to the Notification Center.

[/only]

[only CLOUD-RT]

3. Click Add Broker. Adding a Broker VM to a cluster overrides all previous Broker VM settings and disables all active applets on this Broker VM. When the Broker VM is added to a cluster, the cluster configuration and cluster applet settings propagate to the Broker VM. The state of the applets on the Broker VM is dependent on the [applet mode](../../../configure-cortex-xsiam/data-management/broker-vm/broker-vm-high-availability-cluster.md) and Broker VM node role in the cluster. When the operation completes, a notification is added to the Notification Center.

[/only]
