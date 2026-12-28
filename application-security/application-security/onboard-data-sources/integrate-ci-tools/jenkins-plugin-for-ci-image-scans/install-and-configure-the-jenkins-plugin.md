---
description: Install the Jenkins plugin and connect it to your tenant.
tags:
  - cortex-cloud
  - appsec
---

# Install and configure the Jenkins plugin

## Install the plugin

Install the plugin from the Jenkins Plugin Manager, or upload the plugin archive file directly.

{% tabs %}
{% tab title="Plugin Manager" %}
1. In Jenkins, select **Manage Jenkins > Plugins > Available plugins**.
2. Search for Cortex Cloud.
3. Select the Cortex Cloud plugin and install the Cortex Cloud plugin.
4. Restart Jenkins if prompted for a restart.
{% endtab %}

{% tab title="Plugin archive file" %}
1. Obtain the Cortex Cloud plugin archive file.
2. Select **Manage Jenkins > Plugins > Advanced settings**.
3. Under **Deploy Plugin**, upload the plugin archive file and deploy the plugin archive file.
4. Restart Jenkins if prompted for a restart.
{% endtab %}
{% endtabs %}

**Result**: A Cortex Cloud section appears under **Manage Jenkins > System**. The Scan container image with Cortex Cloud build step becomes available in the job configuration form, and the equivalent scan step becomes available in Pipeline scripts.

## Configure the tenant connection

Configure the tenant connection once per Jenkins controller. Every job that runs a Cortex Cloud scan uses this connection.

#### Prerequisites

* In Jenkins: The **Overall/Administer** permission
* In **Cortex Cloud**: The API base URL, API key, and API key ID from the Cortex Cloud tenant. See [#prerequisites](..#prerequisites "mention")

#### Configuration steps

1. Select **Manage Jenkins > System** and locate the **Cortex Cloud** section.
2. In **API base URL**, enter the **tenant API URL** in the form `https://api-<tenant>.xdr.<region>.paloaltonetworks.com`.\
   The API base URL must use HTTPS and must resolve to a public Cortex Cloud tenant. Jenkins rejects a loopback address, a link-local address, and a private or internal address.
3. In **API key**, enter the **Cortex Cloud API key**. Jenkins stores the API key encrypted and never renders the API key back in plain text.
4. In **API key ID**, enter the numeric API key ID. A non-numeric value produces a warning but does not block saving.
5. To use a pre-installed Cortex Unified CLI binary, expand **Advanced** and enter the absolute path to the binary in **CLI path (optional)**. Leave CLI path (optional) blank to have the plugin download and cache the Cortex Unified CLI automatically on each agent.
6. To write verbose Cortex Unified CLI output to the build log, expand **Advanced** and select **Debug logging**. This writes the CLI command line for every scan and the output for scans that pass (exit code `0`). Output for failed scans (non-zero exit codes) and CLI errors are always logged automatically.
7. Select **Test Connection**.
8. Save the configuration.

**Result**: **Test Connection** returns **Successfully connected to the Cortex tenant** when the API base URL and credentials are valid and the tenant is reachable. Test Connection performs a credential and reachability check only; Test Connection does not run a scan.

**Note**: **If CLI path (optional)** points to a path that does not exist on an agent, the plugin logs the missing path and downloads the Cortex Unified CLI instead of failing the build.

### Add a scan to a Freestyle job

#### Prerequisites

A configured tenant connection, the Job/Configure permission, and a build agent with a reachable Docker daemon.

#### Job configuration steps

1. Open the Freestyle job and select **Configure**.
2. Under **Build Steps**, add the **Scan container image with Cortex Cloud** build step.
3. In **Image**, enter the image reference to scan, for example `myrepo/app:1.2.3`. The Image field expands environment variables, so `myrepo/app:${BUILD_NUMBER}` resolves at build time.
4. To set a gating strategy or override a scan default, expand **Advanced**. Every option other than Image is under Advanced. See [reference-a-build-step-options](references/reference-a-build-step-options "mention").\
   For recommendations on selecting a gating strategy and verifying that your gate blocks correctly, see [reference-e-gating-strategies-and-verification](references/reference-e-gating-strategies-and-verification "mention").
5. Save the job.\
   \
   **Result**: Each build runs the image scan and attaches a Cortex Cloud Scan result to the build.

IMPORTANT: Place the scan build step after the step that builds or pulls the image, and before any step that pushes the image to a registry. A scan that runs after the push cannot prevent a vulnerable image from reaching the registry.

### Add a scan to a Pipeline job

Use the `cortexScanImage` step. Only `image` is required. Use one of the following options.

{% tabs %}
{% tab title="Minimal" %}
Inherit every default and gate on the tenant verdict only.

```
cortexScanImage image: 'myrepo/app:1.2.3'
```
{% endtab %}

{% tab title="Production job" %}
Block scans with High-severity findings and above.

```
cortexScanImage image: 'myrepo/app:1.2.3',
                severityThreshold: 'HIGH',
                failBuildOnPolicyViolation: true
```
{% endtab %}

{% tab title="Full options" %}
Set every available scan option.

```
cortexScanImage image: 'myrepo/app:1.2.3',
                scanName: 'payments-api',
                dockerHost: 'unix:///var/run/docker.sock',
                source: 'jenkins',
                uploadMode: 'upload',
                timeout: 120,
                severityThreshold: 'HIGH',
                failBuildOnPolicyViolation: true,
                failOnUnparseableResults: true
```
{% endtab %}
{% endtabs %}

The plugin passes uploadMode and source through to the Cortex Unified CLI without interpreting either value. For the values uploadMode accepts and their effect on what leaves the build agent, see [Cortex CLI](https://app.gitbook.com/s/mxWuY3s7AUvWfzCV9p1A/cortex-cli "mention").

**Caution**: `uploadMode` controls whether scan findings and source context leave the build agent. Confirm the value against the Cortex Unified CLI user guide before setting **uploadMode** in a pipeline subject to a data-residency requirement. The plugin does not validate the value; an unrecognized value is rejected by the Cortex Unified CLI at scan time.

**Result:** The build fails with an `AbortException` when a gate fires. For the severity gate, the build log names the threshold and the number of findings at or above the threshold. When a severity threshold is set but the scan output cannot be parsed, the build log reports that the threshold could not be evaluated. For the exit code gate, the build log names the Cortex Unified CLI exit code.\
\
\
<br>
