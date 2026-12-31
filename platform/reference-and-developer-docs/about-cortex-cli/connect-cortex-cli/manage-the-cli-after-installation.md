# Manage the CLI after installation
> Manage Cortex CLI installations and updates for security scans in Cortex.
Applies to: XSIAM CLOUD-PM CLOUD-RT
src: cortex-xsiam/reference-and-developer-docs/about-cortex-cli/connect-cortex-cli/manage-the-cli-after-installation, cortex-cloud-posture-management/cortex-cli/connect-cortex-cli/manage-the-cli-after-installation, cortex-cloud-runtime-security/cortex-cli/connect-cortex-cli/manage-the-cli-after-installation

Manage Cortex CLI with a package manager or download script. Use either method in CI/CD pipelines or local environments.

## Package managers

### macOS and Linux

*   **Upgrade to the latest version**

[only XSIAM]

    ```bash
    brew upgrade cortexcli
    ```

    If you installed the CLI before Homebrew 6.0.0 and `brew upgrade cortexcli` fails with an untrusted tap error, run `brew trust --tap paloaltonetworks/cortexcli`, and then run the upgrade again.

[/only]

[only CLOUD-PM CLOUD-RT]

    ```programlisting
    brew upgrade cortexcli
    ```

### Note
If you installed the CLI before Homebrew 6.0.0 and `brew upgrade cortexcli` fails with an untrusted tap error, run `brew trust --tap paloaltonetworks/cortexcli`, and then run the upgrade again.

[/only]

*   **Pin the installed version**

[only XSIAM]

    ```bash
    brew pin cortexcli
    ```
*   **Uninstall the CLI**

    ```bash
    brew uninstall cortexcli
    ```

[/only]

[only CLOUD-PM CLOUD-RT]

    ```programlisting
    brew pin cortexcli
    ```
*   **Uninstall the CLI**

    ```programlisting
    brew uninstall cortexcli
    ```

[/only]

### Windows

*   **Upgrade to the latest version**

[only XSIAM]

    ```powershell
    scoop update cortexcli
    ```
*   **Prevent upgrades**

    ```powershell
    scoop hold cortexcli
    ```
*   **Allow upgrades again**

    ```powershell
    scoop unhold cortexcli
    ```
*   **Uninstall the CLI**

    ```powershell
    scoop uninstall cortexcli
    ```

[/only]

[only CLOUD-PM CLOUD-RT]

    ```programlisting
    scoop update cortexcli
    ```
*   **Prevent upgrades**

    ```programlisting
    scoop hold cortexcli
    ```
*   **Allow upgrades again**

    ```programlisting
    scoop unhold cortexcli
    ```
*   **Uninstall the CLI**

    ```programlisting
    scoop uninstall cortexcli
    ```

[/only]

## Automate binary downloads

Use this script for a manual installation. It downloads the latest release for your operating system and architecture. Replace your existing binary with the downloaded file. On macOS and Linux, make it executable with `chmod +x`.

[only XSIAM]

```bash
crtx_resp=$(curl --fail "<CORTEX_API_URL>/public_api/v1/unified-cli/releases/download-link?os=<OS>&architecture=<ARCH>" \
  -H "x-xdr-auth-id: <AUTH_ID>" \
  -H "Authorization: ${CORTEX_API_KEY}") \
  && crtx_url=$(echo $crtx_resp | jq -r ".signed_url") \
  && crtx_file=$(echo $crtx_resp | jq -r ".file_name") \
  && curl -o $crtx_file $crtx_url
```

[/only]

[only CLOUD-PM CLOUD-RT]

```programlisting
crtx_resp=$(curl --fail "<CORTEX_API_URL>/public_api/v1/unified-cli/releases/download-link?os=<OS>&architecture=<ARCH>" \
  -H "x-xdr-auth-id: <AUTH_ID>" \
  -H "Authorization: ${CORTEX_API_KEY}") \
  && crtx_url=$(echo $crtx_resp | jq -r ".signed_url") \
  && crtx_file=$(echo $crtx_resp | jq -r ".file_name") \
  && curl -o $crtx_file $crtx_url
```

[/only]

### Replace the placeholders

* `CORTEX_API_KEY`: Your API key
* `<CORTEX_API_URL>`: Your tenant API base URL
* `<AUTH_ID>`: Your API key ID value
* `<OS>`: Your operating system — `linux`, `darwin`, or `windows`
* `<ARCH>`: Your system architecture — such as `amd64` or `arm64`

For credential configuration options, see [Authenticate credentials](authenticate-credentials.md).

### How the script works

The script:

1. Requests a signed download link from Cortex for the latest release matching your OS and architecture.
2. Uses `jq` to extract the signed URL and binary filename.
3. Downloads the binary from the signed URL.
