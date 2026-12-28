---
description: Install Cortex CLI, configure authentication, and review module requirements.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Connect Cortex CLI

Connect Cortex CLI to scan supported Cortex Cloud modules and gain insights into your security posture, enabling you to identify, analyze and address potential risks.

## Prerequisites and requirements

### System requirements

{% tabs %}
{% tab title="macOS" %}
On Intel Core i7 Macs, such as Sequoia, install `vectorscan`:

```bash
brew install vectorscan
```
{% endtab %}

{% tab title="Linux" %}
* **RHEL 8.10 and Red Hat UBI 9:** Install `patchelf` and `zstd`.
* **Ubuntu 20:** Install `prefetch`.
*   **Ubuntu linux-amd64:** Install `libhyperscan5`.

    ```bash
    sudo apt install libhyperscan5
    ```
{% endtab %}

{% tab title="Windows" %}
Windows supports AMD64 and ARM64 architectures.

**Cortex Cloud IDE extension**

If you run terminal actions from a Cortex Cloud IDE extension, use Command Prompt. PowerShell is unsupported for these actions.
{% endtab %}
{% endtabs %}

### Utility requirements for cURL-based downloads

Install both `curl` and `jq`. Install `jq` for your platform:

{% tabs %}
{% tab title="macOS" %}
```bash
brew install jq
```
{% endtab %}

{% tab title="Ubuntu or Debian" %}
```bash
sudo apt-get install jq
```
{% endtab %}

{% tab title="Red Hat, CentOS, or Fedora" %}
```bash
sudo yum install jq
```
{% endtab %}

{% tab title="Windows" %}
Download `jq` from [jq GitHub releases](https://github.com/stedolan/jq/releases), or run:

```bash
choco install jq
```
{% endtab %}
{% endtabs %}

### Authentication and permissions

* **API key:** The CLI authenticates with an API key. No CLI roles exist by default. Ensure the key's role has the required permissions
* **API Security level:** Set the API key security level to `Standard`. Scans fail with the `Advanced` level
* **Local scans only:** Use a role with `CLI Read Only` read-only permissions
* **Upload results:** Use a role with `CLI View/Edit` write permissions

For permission details, see [Cortex CLI](cortex-cli).

Configure how the CLI uses your API key in [Authenticate credentials](connect-cortex-cli/authenticate-credentials).

Generate API keys in the UI, or use the self-service workflow to create role-restricted CLI and IDE keys through the Public API. The self-service workflow uses a Primary API key. See [Self-service API keys for CLI scans](connect-cortex-cli/self-service-api-keys-for-cli-scans).

## Installation workflows

You can choose from three main installation workflows:

* [Package manager](installation-workflows#install-through-a-package-manager): The recommended developer workflow. Use Homebrew on macOS or Linux, or Scoop on Windows
* [Manual download](installation-workflows#manual-download): Download binaries directly for any operating system
* [UI-based installation](installation-workflows#ui-based-installation): Download and authenticate the CLI from your tenant

## Post-installation configuration

After installation, you can upgrade, pin, uninstall, or update Cortex CLI through automated downloads. Refer to [manage the CLI](connect-cortex-cli/manage-the-cli-after-installation) for more information.

## Module requirements and supported environments

### Global module support

Application Security, Cloud Workload Protection, and API Security (WAAS) support:

* **Ubuntu 26.04.1:** Kernel `7.0.12`, glibc `2.43`

### CWP module support and environments

#### Supported Linux environments

The CWP module supports these Linux environments:

* **RHEL 9**: Kernel `5.14`, glibc `2.34`
* **RHEL 10**: Kernel `6.12`, glibc `2.39`
* **Red Hat UBI 9**: glibc `2.34`
* **Debian 12**: Kernel `6.1.27`, glibc `2.36`
* **Ubuntu 22.04**: Kernel `5.15`, glibc `2.35`
* **Ubuntu 24.04**: Kernel `6.8`, glibc `2.39`
* **Amazon Linux 2023**: Kernel `6.1`, glibc `2.34`

The CWP module doesn't support Ubuntu `18.04` or Ubuntu `20.04`.

#### CWP requirements

**Runtime requirements**

The CWP module runs CWP commands, such as `cortexcli image scan`. Cortex CLI downloads the CWP module the first time you run a CWP command. The host that runs Cortex CLI must meet these requirements:

* **glibc**: The host runs glibc 2.34 or later. To check the glibc version, run `ldd --version`.
* **Hyperscan library**: linux-amd64 hosts have the Hyperscan library file, `libhs.so.5`, installed.

To install the Hyperscan library on a linux-amd64 host, use the following commands:

<table><thead><tr><th>Distribution</th><th width="296.94140625">Command</th><th>Notes</th></tr></thead><tbody><tr><td>Ubuntu or Debian<br></td><td><code>sudo apt install libhyperscan5</code><br></td><td>–<br></td></tr><tr><td>RHEL or Red Hat UBI<br></td><td><code>sudo dnf install hyperscan</code><br></td><td>Enable the EPEL repository before you run the command.<br></td></tr></tbody></table>

### AppSec module support and environments

#### Supported Linux environments

The AppSec module supports these Linux environments:

* **RHEL 10:** Kernel `6.12`, glibc `2.39`
* **Debian 12:** Kernel `6.1.27`, glibc `2.36`
* **Ubuntu 18.04:** Kernel `4.15`, glibc `2.27`
* **Ubuntu 20.04:** Kernel `5.4`, glibc `2.31`
* **Ubuntu 22.04:** Kernel `5.15`, glibc `2.35`
* **Ubuntu 24.04:** Kernel `6.8`, glibc `2.39`

#### SCA requirements

**Runtime requirements**

Install these runtime layers on the host running Cortex Unified CLI:

* **Layer 1 (the baseline):** `Node.js v22+` is enforced. It is required to boot the SCA engine.
* **Layer 2 (per-ecosystem toolchain):** Install the native language runtime or package manager for the code being scanned. Without the matching toolchain, the SCA engine cannot resolve dependencies.

| Scanned project type | Additional toolchain needed locally, beyond Node v22 |
| -------------------- | ---------------------------------------------------- |
| Java (Maven)         | JDK and `mvn`                                        |
| Java (Gradle)        | JDK and `gradle`                                     |
| .NET                 | .NET SDK (`dotnet`)                                  |
| Python               | Python and `pip` or `pipenv`                         |
| Ruby                 | Ruby and `bundler`                                   |
| Go                   | Go toolchain                                         |
| JavaScript/Node      | `npm` or `yarn` (covered by Node v22)                |

**Suppression requirements**

These practices are required for SCA vulnerability suppression:

* Run the CLI from the current working directory. Use its absolute path.
* Set `--repo-id` to `<repo_owner_name>/<repo_name>`.
* Exact match: The `<repo_name>` in your parameter **must** precisely match the exact name of your local directory.

For example, when the working directory is `Users/test/<repo_name>`, use:

```bash
--repo-id <repo_owner_name>/<repo_name>
```

#### IaC requirements

For supported frameworks and languages, see [Supported frameworks and languages](https://app.gitbook.com/s/8Z0RLJ1BFF5TQL8VtUeK/code-security/code-security-scanners/infrastructure-as-code-iac-misconfiguration-scanner/supported-frameworks-and-languages).

* **Helm:** Requires Helm **v3.x** or **v4.x**
* **Kustomize:** Requires either `kubectl` **v1.14 (or later)**, or any version of a standalone `kustomize` binary

## Troubleshooting

<details>

<summary><code>cortexcli --version</code> shows an unexpected version</summary>

An older `cortexcli` binary may appear earlier in your `PATH`. This can come from a `.pkg` installer, manual download, or tenant download.

#### Find every installed copy

{% tabs %}
{% tab title="macOS or Linux" %}
```programlisting
which -a cortexcli
```
{% endtab %}

{% tab title="Windows" %}
```programlisting
where.exe cortexcli
```
{% endtab %}
{% endtabs %}

#### Check the package manager location

The package-managed binary should be at one of these locations:

* **macOS with Homebrew:** `/opt/homebrew/bin/cortexcli` or `/usr/local/bin/cortexcli`
* **Linux with Homebrew:** `/home/linuxbrew/.linuxbrew/bin/cortexcli`
* **Windows with Scoop:** `%USERPROFILE%\scoop\shims\cortexcli.exe`

#### Remove the older copy

* **macOS `.pkg` installer:** Run `sudo rm /usr/local/bin/cortexcli`.
* **Manual or tenant download:** Delete the binary path returned by the command.
* **Windows installer:** Uninstall it in **Settings** → **Apps** → **Installed apps**.

Open a new terminal. Then run `cortexcli --version` again.

</details>

<details>

<summary>CWP commands fail because the CWP module can't load</summary>

CWP commands, such as `cortexcli image scan`, fail when the host that runs Cortex CLI is missing a system library that the CWP module depends on. At the default log level, Cortex CLI displays a general error and doesn't display the name of the missing system library.

\
To find and resolve the missing system library, perform the following steps on the host that runs Cortex CLI.

#### Display the detailed error with debug logging

To display the detailed error, run the CWP command again with debug logging enabled, and save the command output to a file. Add `LOG_LEVEL=DEBUG` before the command, and add `> debug.log 2>&1` to the end of the command, for example:

```
LOG_LEVEL=DEBUG cortexcli --api-base-url <API_URL> --api-key <API_KEY> --api-key-id <API_KEY_ID> image scan --archive <IMAGE_ARCHIVE>.tar > debug.log 2>&1
```

The command uses the following elements:<br>

* `LOG_LEVEL=DEBUG`: Enables debug logging for this command only.
* `> debug.log`: Saves the standard output to the `debug.log` file in the current directory.
* `2>&1`: Saves the standard error to the same `debug.log` file.

Cortex CLI writes messages to both standard output and standard error. Saving both streams to one file keeps the debug messages, errors, and command output together in the order that they occur.\
Keep `2>&1` after `> debug.log`. If you reverse the order, standard error appears in the terminal and isn't saved to the `debug.log` file.\
The command doesn't display output in the terminal. To view the output, open the `debug.log` file.\
In the `debug.log` file, error messages that indicate a missing system library include the following patterns:

```
version `GLIBC_<version>' not found
<library>.so: cannot open shared object file: No such file or directory
```

#### List all missing system libraries

The debug log shows the first system library that the CWP module can't load. To list the system libraries that the CWP module can't find, run the following command on the host that runs Cortex CLI:

```
ldd ~/.cortexcli/CWP/cwp.so | grep "not found"
```

The command returns one line for each missing system library or library version. If the command returns no output, the CWP module has all the system libraries that it depends on.

#### Resolve the missing system library

To resolve the missing system library, find the error in the command output in the following table and apply the resolution:

| <p>Error contains<br></p>                               | <p>Cause<br></p>                                                          | <p>Resolution<br></p>                                                                                                                                                                |
| ------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| <p><code>GLIBC_&#x3C;version>' not found</code><br></p> | <p>The host runs a glibc version earlier than 2.34.<br></p>               | <p>Run Cortex CLI on a host that runs glibc 2.34 or later, such as Ubuntu 22.04 or later, Debian 12, RHEL 9 or later, or Amazon Linux 2023.<br></p>                                  |
| <p><code>libhs.so.5</code><br></p>                      | <p>The Hyperscan library isn't installed on the linux-amd64 host.<br></p> | <p>On Ubuntu or Debian, run <code>sudo apt install libhyperscan5</code>. On RHEL or Red Hat UBI, enable the EPEL repository and run <code>sudo dnf install hyperscan</code>.<br></p> |
| <p>Any other library name<br></p>                       | <p>A different system library isn't installed on the host.<br></p>        | <p>Install the package that provides the library for your distribution.<br></p>                                                                                                      |

After you resolve the missing system library, run the CWP command again. If the CWP command still fails, contact Palo Alto Networks Support.

</details>

<br>

## Learn more

* [Installation workflows](connect-cortex-cli/installation-workflows)
* [Manage the CLI after installation](connect-cortex-cli/manage-the-cli-after-installation)
* [Authenticate credentials](connect-cortex-cli/authenticate-credentials)
* [Self-service API keys for CLI scans](connect-cortex-cli/self-service-api-keys-for-cli-scans)
