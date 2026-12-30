# Cloud workload preventive action

Path: Cortex Cloud Runtime Security > Rules and Policies > Cloud Workload Policies and Rules > Cloud workload policies > Cloud workload preventive action
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/rules-and-policies/cloud-workload-policies-and-rules/cloud-workload-policies/cloud-workload-preventive-action
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/rules-and-policies/cloud-workload-policies-and-rules/cloud-workload-policies/cloud-workload-preventive-action
Applies to: Cortex Cloud
Products: cortex-cloud-runtime, cortex-cloud
Summary: Understand preventive actions that block noncompliant cloud workloads.

Some Cloud Workload policies provide a **Prevent and Create an Issue** action that enforces compliance during deployments.

### **Prevention action for runtime stage policies**

The Prevent action at Runtime applies only to Kubernetes Workload Images assets.

When a Kubernetes Workload image violates a policy, the Kubernetes Admission Controller (on clusters where the KSPM Connector is deployed and Admission Control is enabled) can block it from being admitted to the cluster.

For all other asset types within the policy scope, no runtime prevention will occur. Instead, the violation will result in an Issue being created.

### **Prerequisites**

Ensure that your cluster has the Posture Management (KSPM) Connector deployed with the Admission Controller functionality enabled.

You can manage these deployments from the Kubernetes Connectivity Management page.

To access the [Kubernetes Connectivity Management](../../../cortex-cloud-data-sources-and-connectors/administration-and-troubleshooting/manage-instances/manage-kubernetes-connector-instances.md), navigate to the following URL in your tenant environment: https://\[TENANT-ADDRESS]/cwp/k8s-management.

### **Important considerations**

* **Recommended Approach**: Begin with the **Create an Issue** action to validate results before selecting **Prevent and Create an Issue**. This helps prevent potential disruptions to your applications or development workflows.
* **Impact on New Deployments**: The **Prevent and Create an Issue** action affects only new or future deployments that meet the prevention criteria. It does not impact cloud workload assets that are already deployed.

### **Prevention action for CI stage Policies**

Prevention actions in the CI stage triggers a pipeline failure by returning an exit code of 2 in the CI tool.
