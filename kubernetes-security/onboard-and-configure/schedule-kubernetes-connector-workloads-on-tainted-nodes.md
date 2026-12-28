---
description: >-
  Configure Kubernetes Connector tolerations to control workloads on tainted
  nodes.
tags:
  - cortex-cloud
  - kspm
---

# Schedule Kubernetes Connector workloads on tainted nodes

### Overview

Teams often taint Kubernetes nodes to reserve them for specific workloads, such as GPU jobs, dedicated tenants, or system pools. A pod can run on a tainted node only if the pod tolerates the taint. By default, the Kubernetes Connector tolerates every taint, so connector workloads run on all your nodes, and every node is covered.

You can change this per connector workload in your Helm values, for example, to keep a workload off nodes you've reserved. The tradeoff is coverage: a node that a connector workload can't run on loses that workload's protection. For example, a node without the runtime protection DaemonSet has no runtime protection.

Tolerations control only where connector workloads run. They don't add, remove, or change the taints on your nodes, and they don't change how Cortex Cloud evaluates your own workloads.

### How the connector tolerates taints

The chart sets a single `global.tolerations` list that matches every taint key with each of the three taint effects:

```yaml
global:
  tolerations:
    - operator: "Exists"
      effect: "NoSchedule"
    - operator: "Exists"
      effect: "PreferNoSchedule"
    - operator: "Exists"
      effect: "NoExecute"
```

This default lets node-level workloads reach every node, including nodes tainted for GPUs, dedicated tenants, or system pools. If the runtime protection DaemonSet can't run on a node, that node has no runtime protection.

To change where one workload runs, set its `tolerationOverrides` key. An override **replaces** `global.tolerations` for that workload. It isn't merged with it. Each override accepts three kinds of value:

| Value                 | Effect on the workload                                          | Use when                                              |
| --------------------- | --------------------------------------------------------------- | ----------------------------------------------------- |
| `null` (default)      | Uses `global.tolerations`.                                      | You want the chart-wide setting.                      |
| `[]`                  | Tolerates no taints. The workload runs only on untainted nodes. | You want to keep the workload off every tainted node. |
| A list of tolerations | Uses exactly this list and ignores `global.tolerations`.        | You want the workload on specific tainted nodes only. |

{% hint style="warning" %}
**Important:** A list override drops every entry in `global.tolerations` for that workload. If you add a single toleration for a GPU taint, the workload no longer tolerates any other taint. Include every toleration the workload needs.
{% endhint %}

### Per-workload override keys

All override keys go under `konnector-template` in your values file.

| Override key                                            | Workload                                    |
| ------------------------------------------------------- | ------------------------------------------- |
| `coreValues.tolerationOverrides.k8sConnector`           | `cortex-manager` Deployment                 |
| `postureValues.tolerationOverrides.admissionController` | `cortex-admission` Deployment               |
| `postureValues.tolerationOverrides.jobOrchestrator`     | `cortex-job-orchestrator` CronJob           |
| `monitoringValues.tolerationOverrides.otel`             | `cortex-monitoring` OpenTelemetry collector |
| `realtimeProtectionValues.tolerationOverrides.agent`    | `cortex-realtime` DaemonSet                 |

{% hint style="warning" %}
**Important:** The `jobOrchestrator` override applies only to the job orchestrator pod itself, not to the scanner Jobs it starts. By default, scanner Jobs use `global.tolerations`. To set a different list for one scanner, use `tolerationOverrides.jobs.<scanner>`. Narrowing `jobOrchestrator` doesn't change which nodes scanner Jobs can run on, but make sure the job orchestrator can still be scheduled on at least one node. If it can't, no scans run.
{% endhint %}

### How scanners handle nodes they can't tolerate

The job orchestrator skips node-level scanner Jobs on nodes whose taints the Job doesn't tolerate, so the scan cycle doesn't wait for a node that never accepts the Job.

Skipped nodes aren't host-scanned, and no error reports the skip. If you narrow `global.tolerations` or a scanner's `tolerationOverrides.jobs` list, every node the narrower list doesn't match drops out of that scanner's coverage.

### Keep a connector workload off tainted nodes

Changing a toleration replaces the Pods of the affected workload in the connector namespace only, and your other workloads aren't affected. While the narrower list is in effect, the workload stops running on the excluded nodes. For the runtime protection DaemonSet, those nodes lose runtime protection until you roll back.

The following example keeps the runtime protection DaemonSet off every tainted node.

1. Open the values file you used to install the Kubernetes Connector.
2.  Add the override under `konnector-template`:

    ```yaml
    konnector-template:
      realtimeProtectionValues:
        tolerationOverrides:
          agent: []
    ```
3.  Apply the change. Run the same command you used to deploy the connector, with your updated values file:

    ```sh
    helm upgrade --install konnector <chart-reference> \
      --namespace panw \
      --values <values-file> \
      --set-file konnector-upgrader.rawValuesContent=<values-file>
    ```

    After the connector applies the new values, Kubernetes replaces the `cortex-realtime` Pods. Pods on tainted nodes are removed and aren't rescheduled.

To run a workload on one tainted node pool only, use a list override instead of `[]`. For example, to let the runtime protection DaemonSet run on nodes tainted `gpu:NoSchedule` and on untainted nodes:

```yaml
konnector-template:
  realtimeProtectionValues:
    tolerationOverrides:
      agent:
        - key: "gpu"
          operator: "Exists"
          effect: "NoSchedule"
```

### Verify the toleration change

1.  Check the tolerations on the DaemonSet:

    ```sh
    kubectl get daemonset cortex-realtime --namespace panw \
      -o jsonpath='{.spec.template.spec.tolerations}'
    ```

    An `agent: []` override returns `[]` or nothing.
2.  Confirm the number of scheduled Pods:

    ```sh
    kubectl get daemonset cortex-realtime --namespace panw
    ```

    `DESIRED` equals the number of Linux nodes that the new toleration list matches.

### Roll back a toleration change

If the change removed coverage you need, remove the override from your values file, or set it back to `null`. Then run the same `helm upgrade --install` command again. The workload returns to `global.tolerations` and runs on every node again.
