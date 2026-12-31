# Investigate an internet exposure
> Investigate internet-exposed cloud assets in Cortex using Issues and Graph Search to prioritize and remediate risk.
Applies to: XSIAM CLOUD-PM
Other versions: CLOUD-RT `../../network-exposure-detection/investigate-an-internet-exposure.md`
src: cortex-xsiam/cloud-security/network-exposure-detection/investigate-an-internet-exposure, cortex-cloud-posture-management/network-exposure-detection/investigate-an-internet-exposure

You can investigate assets exposed to the internet by reviewing issues detected by Cloud Network Analyzer or by using Graph Search.

### **Investigate internet exposure issues**

Review internet exposure issues to learn which assets are exposed to the internet. You can find internet exposure issues under **Cases & Issues**.

1. Go to **Cases & Issues**.
2. Select the **Detection Method** filter and then select the **Cloud Network Analyzer** as the **Detecting Engine**.
3. Select a specific issue to investigate. From the **Overview** tab, you can review:
   * Affected asset
   * Policy that triggered the exposure
   * Exposure details (Public IP, FQDN, protocol, port, and HTTPs response code)
   * Exposure path
4. Navigate to the **Resolution** tab to access remediation guidance. This section provides actionable network-related recommendations, including "Restrict inbound internet exposure" for publicly accessible assets. Click on each recommendation to review it.
5.  From an issue, you can navigate to a specific affected asset and investigate further by clicking on the **Network** tab. The Network tab provides in-depth visibility over specific network details and internal network reachability:

[only XSIAM]

    **NOTE:**
The **Network** tab is currently only available for virtual machines.

    **NOTE:**
The **Network** tab is only displayed when you have access to the main asset and associated ones, such as security groups, VPCs and subnets. For more information on Scope-Based Access Control (SBAC) for configuring granular scoping, see Manage user scope.

[/only]

[only CLOUD-PM]

### Note
The **Network** tab is currently only available for virtual machines.
The **Network** tab is only displayed when you have access to the main asset and associated ones, such as security groups, VPCs and subnets. For more information on Scope-Based Access Control (SBAC) for configuring granular scoping, see [Manage user scope](../../onboard-and-configure/post-deployment-steps/manage-user-roles-and-access-management/manage-user-scope.md).

[/only]

    * **Networking Details:** Access details such as where the VM is deployed, connected subnets, and associated network security controls. Review a visual representation of the asset and all the private IPs connected to it.
    * **Networking Security Rules:** An interface to investigate the network rules associated with the asset.

### **Investigate internet-exposed assets using Graph Search**

[only XSIAM]

You can use What is Graph Search? to search for and investigate internet-exposed assets.

[/only]

[only CLOUD-PM]

You can use [What is Graph Search?](../../reference-and-developer-docs/graph-search/what-is-graph-search.md) to search for and investigate internet-exposed assets.

[/only]

1. Go to **Investigation & Response → Search → XQL Search**, and then click **Graph Search**.
2. Define a query that finds selected assets where Internet Exposed = True:
   1. Select one or more specific asset types that are supported by CNA exposure detection, such as a **Virtual Machine** or a **Kubernetes Workload**.
   2. Add a condition **WHERE Internet Exposed = True**.
3. Click **Search**.
4. Click on an object and then click on **View Details** to view details of the asset.
5.  Investigate further by clicking on the **Network** tab. The **Network** tab provides in-depth visibility over specific network details and internal network reachability:

[only XSIAM]

    The **Network** tab is currently only available for virtual machines.
The Network tab is only displayed when you have access to the main asset and associated ones, such as security groups, VPCs and subnets. For more information on Scope-Based Access Control (SBAC) for configuring granular scoping, see Manage user scope.

[/only]

[only CLOUD-PM]

### Note
The **Network** tab is currently only available for virtual machines.
The **Network** tab is only displayed when you have access to the main asset and associated ones, such as security groups, VPCs and subnets. For more information on Scope-Based Access Control (SBAC) for configuring granular scoping, see [Manage user scope](../../onboard-and-configure/post-deployment-steps/manage-user-roles-and-access-management/manage-user-scope.md).

[/only]

    * **Networking Details:** Access details such as where the VM is deployed, connected subnets, and associated network security controls. Review a visual representation of the asset and all the private IPs connected to it.
    * **Networking Security Rules:** An interface to investigate the network rules associated with the asset.
