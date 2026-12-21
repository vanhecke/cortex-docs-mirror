---
description: Run Cortex CLI Code Security scans for applications in Cortex XSIAM.
tags:
  - cortex-xsiam
---

# Cortex CLI usage for Cortex Cloud Application Security

## Run Application Security scans

To scan Application Security, run:

```bash
cortexcli –-api-base-url <API URL> --api-key <API key from the "Authenticate" step in the CLI connector screen> --api-key-id <API Key ID> code scan --directory {{DIRECTORY}} --branch main --repo-id organization/repo-name –output json --output-file-path ./output.json
```

## Command line structure

Start with global flags to authenticate with Cortex Cloud. Then specify the Application Security module and command. Add module-specific flags and any shared CLI flags last.

*   **Global flags**: These flags are part of the initial `cortexcli` command and are necessary to authenticate and connect to Cortex Cloud

    * `--api-base-url`: (Required = true). The public-facing API URL. For more information, see [Connect Cortex CLI](../connect-cortex-cli) and the [Cortex Cloud API reference](https://cortex-docs.paloaltonetworks.com/cortex-cloud-api).
    * `--api-key`: (Required = true). The Cortex XSIAM API key generated when onboarding the CLI as a data source. For more information, see [Connect Cortex CLI](../connect-cortex-cli).
    * `--api-key-id`: (Required = true). The Cortex XSIAM API key ID generated when onboarding the CLI as a data source

    For a comprehensive list of Application Security global flags, see the [Cortex CLI Application Security command line reference](cortex-cli-application-security-command-line-reference).
* **Cortex Cloud Application Security specifics**: Following the global flags, the command specifies the module and the commands required for initiating a scan using the Application Security module:
  * `code scan`: Required - true. This command instructs the CLI to perform an Application Security scan.
  * For the optional flags, see the dedicated Application Security [command line reference](cortex-cli-application-security-command-line-reference).

## CLI usage examples

*   **Send output to a file**: Direct the command's output to a specified file instead of displaying it in the console

    <pre class="language-bash" data-overflow="wrap"><code class="lang-bash">./cortexcli --api-base-url &#x3C;BASE_URL> --api-key &#x3C;API_KEY> --api-key-id &#x3C;API_KEY_ID> code scan --branch &#x3C;branch name> --repo-id &#x3C;repo name> --directory &#x3C;path> --output json --output-file-path &#x3C;path>
    </code></pre>
*   **Perform a scan without upload**: Run a scan for local analysis or testing without uploading the results to Cortex Cloud. This command runs a code scan and saves all standard output (human-readable format) to `scan_results.txt`

    <pre class="language-bash" data-overflow="wrap"><code class="lang-bash">./cortexcli --api-base-url &#x3C;BASE_URL> --api-key &#x3C;API_KEY> --api-key-id &#x3C;API_KEY_ID> code scan --upload-mode no-upload --branch &#x3C;branch name> --repo-id &#x3C;repo name> --directory &#x3C;path>
    </code></pre>

#### Sample outputs

The `cortexcli` provides different options for how scan results are presented.

* **Standard output** (stdout): When no specific output format flags (such as `--output json` or `--output sarif)` are provided, the Cortex CLI will produce standard output directly to your terminal or console
* **JSON output**: To obtain the output of a scan command as a JSON file, specify the flags `--output json --output-file-path ./output.json`. This command saves the detailed scan results in JSON format to output.json in the current directory.

## Exit codes and error handling

For unified CLI and Application Security-specific exit codes and error handling, see[exit-codes-and-error-handling](../exit-codes-and-error-handling "mention").<br>

## Supported flags

The Application Security CLI supports both common Cortex CLI and dedicated Cortex XSIAM Application Security flags.

* For dedicated Cortex XSIAM Application Security flags, see the [Cortex CLI Application Security command line reference](cortex-cli-application-security-command-line-reference)
* For common flags, see the [Cortex CLI common command line reference guide](../cortex-cli-common-command-line-reference-guide).
