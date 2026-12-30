# Create a new custom detection rule

Path: Cortex Cloud Runtime Security > Compliance > Monitor and track compliance adherence > Choose compliance standards from the compliance catalog > Create a new custom detection rule
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/compliance/monitor-and-track-compliance-adherence/choose-compliance-standards-from-the-compliance-catalog/create-a-new-custom-detection-rule
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/compliance/monitor-and-track-compliance-adherence/choose-compliance-standards-from-the-compliance-catalog/create-a-new-custom-detection-rule
Applies to: Cortex Cloud
Products: cortex-cloud-runtime, cortex-cloud
Summary: Create custom detection rules to enforce compliance requirements and to check your organization’s assets.

Creating custom detection rules gives you flexibility to define and enforce security best practices tailored to your organization's objectives, as well as regulatory requirements not already covered by the compliance standards in our catalog.

### Before you begin

Ensure you have a custom compliance control defined to associate the custom detection rule with. For more information, see [Use a built-in or custom standard](use-a-built-in-or-custom-standard.md).

### Create a custom detection rule

1. Go to **Posture Management** → **Rules & Policies** → **Rules** → **Cloud Workload**.
2. On the **Cloud Workload Rules** page, click **Create Custom Rule**.
3. Enter the following settings:
   * **Rule name**: A descriptive name for the custom rule.
   * **Description**: An optional field for adding additional details or context about the rule, such as its purpose or intended behavior.
4. Select a **Scanner** to execute the Custom Detection Rule and its associated script. The options are:
   * **Agentless Disk Scan**
   * **Kubernetes Connector**
   * **XDR Agent**
5. Configure settings specific to the scanner you select.

<details>

<summary>Agentless Disk Scan settings</summary>

| Field | Description |
| --- | --- |
| Operating System | The operating system targeted by the rule. The available options are Linux and Windows. |
| Input file(s) path | The full file path for one or more files. For example, `/nfs/an/disks/jj/home/dir/file.txt`. |

#### Define the Rule (Rego)

Use Rego to define the custom detection logic. Use the default code as a reference or starting point. For more information, see [Policy Language](https://www.openpolicyagent.org/docs/policy-language#learning-rego).

##### Example 1

**Input**

```json
{
  "/var/log/auth.log": {
    "content": "Failed password for invalid user test from 192.168.1.1 port 22 ssh2\n",
    "metadata": {
      "file_type": "file",
      "gid": 1000,
      "last_modified": 1737292449,
      "permissions": 436,
      "size": 6000,
      "uid": 1001
    },
    "path": "/var/log/auth.log"
  }
}
```

**Script**

```go
package panw.compliance

import rego.v1

match contains {"msg": msg} if {
  authLogFile := input["/var/log/auth.log"]
  contains(authLogFile.content, "Failed password")
  authLogFile.metadata.permissions == 436
  authLogFile.metadata.size > 5000
  msg := "Failed login attempts detected in /var/log/auth.log"
}
```

**Output**

```json
{
  "match": [
    {
      "msg": "Failed login attempts detected in /var/log/auth.log"
    }
  ]
}
```

##### Example 2

**Input**

```json
{
  "/etc/passwd": {
    "content": "root0:0:root:/root:/bin/bash\nuser1:*:1001:1001:User One:/home/user1:/bin/bash\n",
    "metadata": {
      "file_type": "file",
      "gid": 1001,
      "last_modified": 1737292449,
      "permissions": 644,
      "size": 100,
      "uid": 1002
    },
    "path": "/etc/passwd"
  }
}
```

**Script**

```go
package panw.compliance

import rego.v1

match contains {"msg": msg} if {
  passwdFile := input["/etc/passwd"]
  passwdFile.metadata.file_type == "file"
  passwdFile.metadata.permissions == 644
  passwdFile.metadata.size < 200
  contains(passwdFile.content, ":*:")
  msg := "Empty or suspicious password detected in /etc/passwd"
}
```

**Output**

```json
{
  "match": [
    {
      "msg": "Empty or suspicious password detected in /etc/passwd"
    }
  ]
}
```

##### Example 3

**Input**

```json
{
  "/etc/shadow": {
    "content": "root:$6$abc123$abc123abc123abc123abc123abc123abc123abc123abc123abc123abc123abc123abc123abc123abc123abc123:17542:0:99999:7:::",
    "metadata": {
      "file_type": "file",
      "gid": 1001,
      "last_modified": 1737292449,
      "permissions": 640,
      "size": 100,
      "uid": 1002
    },
    "path": "/etc/shadow"
  }
}
```

**Script**

```go
package panw.compliance

import rego.v1

match contains {"msg": msg} if {
  shadowFile := input["/etc/shadow"]
  shadowFile.metadata.file_type == "file"
  shadowFile.metadata.permissions != 600
  shadowFile.metadata.size > 30
  contains(shadowFile.content, "::")
  msg := "Empty or weak password detected in /etc/shadow"
}
```

**Output**

```json
{
  "match": [
    {
      "msg": "Empty or weak password detected in /etc/shadow"
    }
  ]
}
```

</details>

<details>

<summary>Kubernetes Connector settings</summary>

- Kubernetes Resources: **Namespaces**: Logical partitions within a Kubernetes cluster that allow resource isolation and organization.
- Kubernetes Resources: **ReplicaSets**: Ensures a specified number of pod replicas are running at all times by automatically scaling up or down.
- Kubernetes Resources: **Deployments**: Manages and control pod replicas by providing declarative updates for ReplicaSets, enabling rolling updates and rollbacks.
- Kubernetes Resources: **StatefulSets**: Deploys stateful applications that require persistent identity and storage, ensuring stable pod names and ordered scaling.
- Kubernetes Resources: **DaemonSets**: Ensures that a copy of a specific pod runs on all or selected nodes in the cluster, commonly used for logging and monitoring agents.
- Kubernetes Resources: **Jobs**: Runs one-time or short-lived workloads that complete execution and then terminate.
- Kubernetes Resources: **CronJobs**: Defines scheduled jobs that run at specified times or intervals, similar to Linux cron jobs.
- Kubernetes Resources: **ClusterRoles**: Defines permissions at the cluster level, granting access to resources across all namespaces.
- Kubernetes Resources: **Roles**: Defines permissions within a specific namespace, restricting access to resources within a specific namespace.
- Kubernetes Resources: **RoleBindings**: Associates a role with a user, group, or service account within a specific namespace.
- Kubernetes Resources: **ClusterRoleBindings**: Associates a cluster role with users, groups, or service accounts at the cluster-wide level.
- Kubernetes Resources: **NetworkPolicies**: Defines rules that control the communication between pods and other network entities within the cluster, enforcing security restrictions.
- Kubernetes Resources: **Services**: Exposes a set of pods as a network service, allowing stable communication within and outside the cluster.
- Kubernetes Resources: **ServiceAccounts**: Provides an identity for pods to authenticate against the Kubernetes API, allowing controlled access to resources.
- Kubernetes Resources: **Endpoints**: Represents the actual network addresses of the pods backing a service, dynamically updated as pods start or stop.
- Kubernetes Resources: **Ingresses**: Manages external access to services, providing HTTP/HTTPS routing, load balancing, and SSL termination.
- Kubernetes Resources: **ConfigMaps**: Stores non-sensitive configuration data in key-value pairs, allowing applications to retrieve configuration without modifying container images.
- Kubernetes Resources: **Secrets**: Securely stores and manage sensitive data, such as API keys, passwords, and certificates, in an encrypted format.
- Kubernetes Resources: **Nodes**: Defines the physical or virtual machines that run the workloads in a Kubernetes cluster.

#### Define the Rule (Rego)

All custom Rego policies in Cortex must follow this pattern:

```go
package panw.compliance

import rego.v1

match contains {"msg": msg} if {
# Your detection logic here
msg := "Description of the finding"
}
```

> **Note:** The custom rule must use the `match` term, not `deny` or another term.

</details>

**XDR Agent settings**

**Custom Code Execution**
- Description: &gt; **Note:**
&gt; Enable this setting for the scanner to perform custom compliance checks by executing user-defined Python scripts.
&gt; Only users with the following roles can enable or disable Custom Code Execution:
&gt; - Account Admin
&gt; - Instance Administrator
&gt; - Deployment Admin
&gt; - Privileged Security Admin
Click Confirm to accept the following terms:
- The Python scripts you provide will be executed in your cloud environment(s).
- This capability is solely for the purpose of enabling you to define the compliance check rules for your cloud environment(s). Any other purposes are expressly prohibited.
- Any actions involving WRITE, MODIFY, or DELETE operations on your cloud environment(s) are strictly prohibited. It is your responsibility to ensure that your custom Python scripts only perform read-only operations on your cloud environment(s) explicitly for compliance check purposes.
- You are solely responsible for the quality, content, use, and execution results of your Python script. You assume all risks and liabilities arising from executing your Python script(s), including any potential errors, damages, or consequences resulting from its use.
After you confirm accepting the terms, the rest of the XDR Agent settings appear.
 |
| Operating System         | The operating system targeted by the rule. The available options are:
- Linux
- Windows
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Define the Rule (Python) | &gt; **Warning:**
&gt; Use Python to define the custom detection logic.
&gt; This section supports syntax highlighting and validation (IntelliSense) to help users create accurate and efficient rules.
&gt; Use the default code in this box as a reference or starting point.
&gt; The custom Python scripts are intended to be executed exclusively for compliance checks and validations. To ensure the scripts are used properly and no security risks or unintended changes occur, the system implements the following restrictions and safeguards:
&gt; - Only a predefined set of Python libraries and functions required for compliance checks are available for use. Libraries or functions that enable writing, deleting, or creating operations are excluded.
&gt; - Only authorized users with specific permissions can create or update custom scripts. This ensures that only trusted individuals can define compliance checks.
                                                                                                                                                                                                                                                                                                                                                                                   |

6. For **Compliance Violation Severity**, define the severity level of the compliance violation to ensure proper categorization and prioritization. Possible values are:
   * Critical
   * High
   * Medium
   * Low
   * Informational
7. For **Compliance Controls**, assign the rule to one or more existing compliance controls.

> **Note:** Only Custom Detection Rules (not built-in rules) can be assigned to custom controls.

   a. Click **Add**.\
   b. Select a custom compliance control from the list.\
   c. Click **Assign**.

8. For **Remediation**, you can optionally define the remediation steps to address any detected misconfiguration.
9. Click **Create**.\
   \
   The new rule appears in the Rules List.\
   \
   You can now use the rule to create an issue or monitor adherence to a specific requirement.

### Create an issue

Under **Posture Management → Policies → Cloud Workload**, add the Custom Detection Rule to a **Policy**. This policy automatically runs the rule and creates an issue if the check fails.

### Monitor compliance adherence

Under **Posture Management → Compliance → Catalogs → Standards**, create a custom standard that includes the custom control associated with the Custom Detection Rule, and then create an assessment profile that runs the custom standard. You can then monitor the compliance results in a report. For more information, see [Monitor and track compliance adherence](../../monitor-and-track-compliance-adherence.md).
