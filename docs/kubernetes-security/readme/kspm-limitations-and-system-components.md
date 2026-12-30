# KSPM limitations and system components

Path: Kubernetes Security > Get started with Kubernetes Security > KSPM limitations and system components
Source: https://cortex-docs.paloaltonetworks.com/kubernetes-security/readme/kspm-limitations-and-system-components
Products: cortex-cloud, kspm
Summary: Review Kubernetes security posture management system components, resource requirements, priority classes, and platform limitations.
Refer to KSPM components and limitations for essential details on system architecture, resource requirements, and operational constraints when setting up your environment.

> **Note:** **Note**
>
> **Note:** The CPU and memory limits can be adjusted to align with your resource needs. Refer to configure-kubernetes-connector-resource-limits for information on how to configure.

By default, every Kubernetes Connector workload tolerates every node taint, so the connector runs on all your nodes. To keep a workload off nodes you've tainted and reserved, see [Schedule Kubernetes Connector workloads on tainted nodes](../onboard-and-configure/schedule-kubernetes-connector-workloads-on-tainted-nodes.md).

### KSPM system components

**Core components (continuously running)**:

**cortex-manager**
- Description: This is the system's central engine that continuously monitors and aligns the cluster. It ensures the actual state of your deployment always matches your requested settings by automatically correcting any discrepancies.
- Type: Deployment
- Priority Class\*\*: cortex-critical
- Replicas: 1
- CPU (Req/Limit): 50m / 100m
- Memory (Req/Limit): 100Mi / 200Mi

**cortex-admission**
- Description: The cortex-admission acts as the system validator. It reviews every request to ensure it meets safety and configuration standards before allowing it to proceed.
- Type: Deployment
- Priority Class\*\*: cortex-critical
- Replicas: 3
- CPU (Req/Limit): 50m / 100m
- Memory (Req/Limit): 150Mi / 200Mi

**cortex-monitoring**
- Description: The cortex-monitoring component provides visibility into the health and performance of the system. It tracks metrics, logs, and health checks, acting as an early warning system that alerts operators of bottlenecks or failures.
- Type: Deployment
- Priority Class\*\*: cortex-high
- Replicas: 1
- CPU (Req/Limit): 30m / 100m
- Memory (Req/Limit): 100Mi / 200Mi

**Scheduled components**:

**cortex-syncer**
- Description: The cortex-syncer ensures that information stays consistent across different environments (like the cloud and your local cluster) by constantly updating and matching records.
- Type: CronJob
- Priority Class: cortex-high
- Schedule/Trigger: Every hour
- CPU (Req/Limit): 50m / 150m
- Memory (Req/Limit): 50Mi / 200 Mi

**cortex-job-orchestrator**
- Description: It handles the scheduling and sequencing of background jobs, ensuring they run in the right order and at the right time without overlapping.
- Type: CronJob
- Priority Class: cortex-high
- Schedule/Trigger: Daily (configurable)
- CPU (Req/Limit): 25m / 50m
- Memory (Req/Limit): 75Mi / 100Mi

**cortex-node-vm-discovery**
- Description: It automatically scans the environment to identify and catalog all Virtual Machines (VMs) and nodes that need to be managed or protected.
- Type: Job\*
- Priority Class: cortex-high
- Schedule/Trigger: Ephemeral
- CPU (Req/Limit): 15m / 50m
- Memory (Req/Limit): 50Mi / 100Mi

**cortex-inventory-collector**
- Description: It gathers a detailed inventory or list of all hardware and software components currently running in the cluster so you always know what you have.
- Type: Job\*
- Priority Class: cortex-high
- Schedule/Trigger: Ephemeral
- CPU (Req/Limit): 25m / 50m
- Memory (Req/Limit): 50Mi / 100Mi

**cortex-compliance-node-scanner**
- Description: It checks individual nodes against industry security standards to ensure the underlying servers are configured safely and legally.**Note**: The scanner is integrated into the host-scanner pod from connector version 2.0.x
- Type: 
- Priority Class: 
- Schedule/Trigger: 
- CPU (Req/Limit): 
- Memory (Req/Limit): 

**Job\***
- Description: cortex-high
- Type: Ephemeral
- Priority Class: 25m / 100m
- Schedule/Trigger: 50Mi / 100Mi
- CPU (Req/Limit): 
- Memory (Req/Limit): 

**cortex-host-scanner**
- Description: It performs deep scans of the host operating system to find vulnerabilities, misconfigurations, or hidden security threats.
- Type: Job\*
- Priority Class: cortex-high
- Schedule/Trigger: Ephemeral
- CPU (Req/Limit): 300m / 1000m
- Memory (Req/Limit): 50Mi / 13Gi

**cortex-scan-result-publisher**
- Description: It processes the raw scan results, normalizes them, and publishes them to the Cortex Cloud console so findings are ready to view. This component runs as part of the host-scanner pod.
- Type: Job\*
- Priority Class: cortex-high
- Schedule/Trigger: Ephemeral
- CPU (Req/Limit): 30m / 50m
- Memory (Req/Limit): 50Mi / 500Mi

\*Spawned as ephemeral processes by the job-orchestrator.

**Optional components**:

**cortex-realtime**
- Description: The cortex-realtime is the system's high-speed streaming engine. It provides instantaneous data processing and analysis, allowing the cluster to react to security events or configuration changes the moment they occur.
- Type: 
- Priority Class: 
- Scaling behavior: 
- CPU (Req/Limit): 
- Memory (Req/Limit): 
Refer to the Realtime Protection section in [Onboard the Kubernetes Connector](https://docs-cortex.paloaltonetworks.com/r/Cortex-CLOUD/Cortex-Cloud-Runtime-Security-Documentation/Onboard-the-Kubernetes-Connector?tocId=fVaaPR7F7w9mwf7dcSngWg)
 | DaemonSet | cortex-critical | 1 pod per node   | 200m / 1500m    | 600Mi / 2Gi        |

\*\* A **PriorityClass** is a non-namespaced Kubernetes resource that defines an importance level for pods. This influences their scheduling order and determines if they can evict (preempt) lower-priority pods during resource scarcity to ensure security continuity.

The following PriorityClasses are defined for the Kubernetes Connector:

* cortex-critical (Value: 1,000,010,000): Highest priority for mission-critical security components, including cortex-manager, cortex-admission-controller, and cortex-realtime.
* cortex-high (Value: 100,000,000): High priority for all other KSPM workloads, ensuring they are prioritized over standard, non-essential application traffic.

### KSPM limitations

**Supported operating systems**: Linux

> **Note:** **Note**
>
> **Note:** Windows and Unix are not supported.

**Supported CPU architecture**:

* AMD64 (x86_64)
* ARM64 (aarch64)

**Technical specifications**

* CPU units: 1000m = 1 CPU core
* Memory units: Mi = Mebibytes, Gi = Gibibytes
* Agentless coverage for private EKS and AKS clusters has a reduced inventory and compliance scope and doesn't support private GKE clusters. For details, see [Agentless coverage for private clusters](../onboard-and-configure/agentless-kubernetes-security/agentless-coverage-for-private-clusters.md).
