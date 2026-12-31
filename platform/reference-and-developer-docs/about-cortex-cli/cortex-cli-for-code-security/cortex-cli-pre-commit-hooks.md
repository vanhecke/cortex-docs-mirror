# Cortex CLI pre-commit hooks
> Use Cortex CLI pre-commit hooks to scan code before commits in Cortex.
Applies to: XSIAM CLOUD-PM CLOUD-RT
src: cortex-xsiam/reference-and-developer-docs/about-cortex-cli/cortex-cli-for-code-security/cortex-cli-pre-commit-hooks, cortex-cloud-posture-management/cortex-cli/cortex-cli-for-code-security/cortex-cli-pre-commit-hooks, cortex-cloud-runtime-security/cortex-cli/cortex-cli-for-code-security/cortex-cli-pre-commit-hooks

[only XSIAM]

Integrate the Application Security secrets scanner as a pre-commit hook by installing the Cortex CLI. The scanner executes the hook locally before a commit. This setup ensures secrets checks are enforced before you commit any changes.

[/only]

[only CLOUD-PM CLOUD-RT]

Integrate the Cortex secrets scanner as a pre-commit hook by installing the Cortex CLI. The scanner executes the hook locally before a commit. This setup ensures that secrets checks are enforced before any changes are committed.

[/only]

When setting up pre-commit hooks, you can choose between local hooks and global hooks.

* **Local**: Installs the hook in the `.git/hooks` directory of the **current** repository, ensuring that Cortex secrets scans automatically run on your code before every commit
* **Global**: Installs the hook for **all** Git repositories on your machine, so Cortex secrets scans will automatically run on your code before every commit, regardless of the project

## How to configure pre-commit hooks

**Warning:**
### Prerequisite

These common prerequisites are required for all types of installation (both local and global) of the Cortex CLI pre-commit hook.

[only XSIAM]

* Ensure you have a Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium license.
* Install the CLI binary locally. Refer to [Connect Cortex CLI](../connect-cortex-cli.md) for information about onboarding the CLI
* Obtain Cortex XSIAM API credentials (API Key ID and API Key) available from the CLI onboarding process (see above), and your API base URL. For more information on creating API keys, refer to [Create a new API key](../../../../api/create-a-new-api-key.md)
* **Git**: You must have Git installed on your machine. For installation instructions, refer to the [official Git website](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

[/only]

[only CLOUD-PM CLOUD-RT]

* Ensure you have a license for Cortex
* Install the Cortex CLI binary locally. Refer to [Connect Cortex CLI](../connect-cortex-cli.md) for information about onboarding the CLI
* Obtain Cortex API credentials (API Key ID and API Key) available from the CLI onboarding process (see above), and your API base URL. For more information on creating API keys, refer to [Create a new API key](../../../../api/create-a-new-api-key.md)
* **Git**: You must have Git installed on your machine. For installation instructions, refer to the [official Git website](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

[/only]

1.  Create a directory:

[only XSIAM]

    ```bash
     mkdir -p ~/.cortexcli
    ```
2. Create a `.cortex.yaml` file in the `~/.cortexcli/` directory.
3.  Open the `.cortex.yaml` file and add your Cortex Cloud API credentials and API base URL to the `yaml` file:

[/only]

[only CLOUD-PM CLOUD-RT]

    ```programlisting
     mkdir -p ~/.cortexcli
    ```
2. Create a `.cortex.yaml` file in the `~/.cortexcli/` directory.
3.  Open the `.cortex.yaml` file and add your Cortex API credentials and API base URL to the `yaml` file:

[/only]

    * `CORTEX_API_BASE_URL`: \<replace with the base API URL>
    * `CORTEX_API_KEY_ID`: \<replace with API Key ID>
    * `CORTEX_API_KEY`: \<replace with API Key>

[only XSIAM]

    We recommend configuring Cortex CLI credentials using a configuration file.

[/only]

[only CLOUD-PM CLOUD-RT]

### Note
It is recommended you configure credentials for the Cortex CLI using a configuration file.

[/only]

4.  **For local hooks**: Install the Cortex CLI pre-commit hook package to set up a local hook for the current Git repository:

[only XSIAM]

    For local installation: Install the **pre-commit** framework version 3.2.0 or greater. Refer to [https://pre-commit.com/](https://pre-commit.com/) for installation instructions.

[/only]

[only CLOUD-PM CLOUD-RT]

### Prerequisite
For local installation: Install the **pre-commit** framework version 3.2.0 or greater. Refer to [https://pre-commit.com/](https://pre-commit.com/) for installation instructions.

[/only]

    1.
       *   For **macOS**, you can use **Homebrew**:

[only XSIAM]

           ```bash
            brew install pre-commit
           ```
       *   For other installations, run:

           ```bash
            pip install pre-commit
           ```
    2.  Navigate to the root of your repository → run the following command:

        <pre class="language-bash">`** cortexcli code pre-commit install --mode local
        **`</pre>
5.  **For Global hooks**: Install the Cortex CLI pre-commit hook package to set up hooks for all Git repositories on your machine.

    ```bash
    cortexcli code pre-commit install --mode global
    ```

[/only]

[only CLOUD-PM CLOUD-RT]

           ```programlisting
            brew install pre-commit
           ```
       *   For other installations run:

           ```programlisting
            pip install pre-commit
           ```
    2.  **Navigate to the root of your repository** → **run the following command**:

        ```programlisting
         cortexcli code pre-commit install --mode local
        ```
5.  **For Global hooks**: Install the Cortex CLI pre-commit hook package to set up hooks for all Git repositories on your machine.

    ```programlisting
    cortexcli code pre-commit install --mode global
    ```

[/only]

### Note
The **pre-commit** framework is not required for global mode.

## References

To set up the Cortex CLI as a pre-commit hook on supported platforms, refer to the following official Git documentation for managing hooks:

* **Git Hooks**: A comprehensive guide on all available Git hooks, including `Pre-commit`: [https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks](https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks)
* **Atlassian Git Tutorial**: A tutorial that explains the purpose and usage of both local and server-side hooks, including `pre-commit`: [https://www.atlassian.com/git/tutorials/git-hooks](https://www.atlassian.com/git/tutorials/git-hooks)
