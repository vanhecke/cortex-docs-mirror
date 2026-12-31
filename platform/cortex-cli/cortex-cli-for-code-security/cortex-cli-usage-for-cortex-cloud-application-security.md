# Cortex CLI usage for Cortex
> Use Cortex CLI to run Cortex scans in Cortex.
Applies to: CLOUD-PM CLOUD-RT
src: cortex-cloud-posture-management/cortex-cli/cortex-cli-for-code-security/cortex-cli-usage-for-cortex-cloud-application-security, cortex-cloud-runtime-security/cortex-cli/cortex-cli-for-code-security/cortex-cli-usage-for-cortex-cloud-application-security

## Run Cortex scans

To scan Cortex, run:

```programlisting
cortexcli –-api-base-url <API URL> --api-key <API key from the "Authenticate" step in the CLI connector screen> --api-key-id <API Key ID> code scan --directory {{DIRECTORY}} --branch main --repo-id organization/repo-name –output json --output-file-path ./output.json
```

## Command line structure

The command structure includes global flags which are used for authentication, and then specifies the module name and command specific to Cortex which are followed by dedicated flags unique to this module as well as flags common to all modules.

*   **Global flags**: These flags are part of the initial `cortexcli` command and are necessary to authenticate and connect to Cortex

    * `--api-base-url`: (Required = true). The public facing API URL. Refer to [Connect Cortex CLI](../../reference-and-developer-docs/about-cortex-cli/connect-cortex-cli.md) and the Cortex API reference for more information
    * `--api-key`: (Required = true). The Cortex API key generated when onboarding the CLI as a data source. Refer to [Connect Cortex CLI](https://github.com/iKettles/palo-alto-networks-gitbook/tree/iain/import/document/preview/1149154/README.md#UUID-231a52ac-6db4-328f-9b62-95350b5d79f7) for more information
    * `--api-key-id`: (Required = true). The Cortex API key ID generated when onboarding the CLI as a data source

    For a comprehensive list of Cortex global flags, refer to [Cortex CLI Cortex command line reference](../../reference-and-developer-docs/about-cortex-cli/cortex-cli-for-code-security/cortex-cli-application-security-command-line-reference.md)
* **Cortex specifics**: Following the global flags, the command specifies the module and the commands required for initiating a scan using the Cortex module:
  * `code scan`: Required - true. This command instructs the CLI to perform an Cortex scan.
  * For the optional flags, refer to the dedicated Cortex [command line reference](../../reference-and-developer-docs/about-cortex-cli/cortex-cli-for-code-security/cortex-cli-application-security-command-line-reference.md)

## CLI usage examples

*   **Send output to a file**: Direct the command's output to a specified file instead of displaying it in the console

    ```programlisting
    ./cortexcli --api-base-url <BASE_URL> --api-key <API_KEY> --api-key-id <API_KEY_ID> code scan --branch <branch name> --repo-id <repo name> --directory <path> --output json --output-file-path <path>
    ```
*   **Perform a scan without upload**: Run a scan for local analysis or testing without uploading the results to Cortex. This command runs a code scan and saves all standard output (human-readable format) to `scan_results.txt`

    ```programlisting
    ./cortexcli --api-base-url <BASE_URL> --api-key <API_KEY> --api-key-id <API_KEY_ID> code scan --upload-mode no-upload --branch <branch name> --repo-id <repo name> --directory <path>
    ```

#### Sample outputs

The `cortexcli` provides different options for how scan results are presented.

* **Standard output** (stdout): When no specific output format flags (such as `--output json` or `--output sarif)` are provided, the Cortex CLI will produce standard output directly to your terminal or console
* **JSON output**: To obtain the output of a scan command as a JSON file, specify the flags `--output json --output-file-path ./output.json`. This command will save the detailed scan results in JSON format to output.json in the current directory.

## Exit codes

[only CLOUD-PM]

For both common unified cli exit codes and exit codes specific to specific code cli, refer to [exit-codes-and-error-handling](../../reference-and-developer-docs/about-cortex-cli/exit-codes-and-error-handling.md).

[/only]

[only CLOUD-RT]

For unified cli and Application Security -specific exit codes and error handling, refer to [exit-codes-and-error-handling](../../reference-and-developer-docs/about-cortex-cli/exit-codes-and-error-handling.md).

[/only]

## Supported flags

The Cortex CLI supports both common Cortex CLI and dedicated Cortex flags.

* For dedicated Cortex flags, refer to [Cortex CLI Cortex command line reference](../../reference-and-developer-docs/about-cortex-cli/cortex-cli-for-code-security/cortex-cli-application-security-command-line-reference.md)
* For common flags, refer to [Cortex CLI common command line reference guide](../../reference-and-developer-docs/about-cortex-cli/cortex-cli-common-command-line-reference-guide.md)
