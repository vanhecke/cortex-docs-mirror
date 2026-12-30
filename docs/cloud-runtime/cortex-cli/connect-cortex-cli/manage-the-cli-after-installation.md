# Manage the CLI after installation

Path: Cortex Cloud Runtime Security > Cortex CLI > Connect Cortex CLI > Manage the CLI after installation
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cortex-cli/connect-cortex-cli/manage-the-cli-after-installation
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cortex-cli/connect-cortex-cli/manage-the-cli-after-installation
Applies to: Cortex Cloud
Products: cortex-cloud-runtime, cortex-cloud
Summary: Upgrade, pin, uninstall, or update Cortex CLI through automated downloads.

Manage Cortex CLI with a package manager or download script. Use either method in CI/CD pipelines or local environments.

## Package managers

### macOS and Linux

*   **Upgrade to the latest version**

    ```programlisting
    brew upgrade cortexcli
    ```

    > **Note:**
> NoteIf you installed the CLI before Homebrew 6.0.0 and `brew upgrade cortexcli` fails with an untrusted tap error, run `brew trust --tap paloaltonetworks/cortexcli`, and then run the upgrade again.

*   **Pin the installed version**

    ```programlisting
    brew pin cortexcli
    ```
*   **Uninstall the CLI**

    ```programlisting
    brew uninstall cortexcli
    ```

### Windows

*   **Upgrade to the latest version**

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

## Automate binary downloads

Use this script for a manual installation. It downloads the latest release for your operating system and architecture. Replace your existing binary with the downloaded file. On macOS and Linux, make it executable with `chmod +x`.

```programlisting
crtx_resp=$(curl --fail "<CORTEX_API_URL>/public_api/v1/unified-cli/releases/download-link?os=<OS>&architecture=<ARCH>" \
  -H "x-xdr-auth-id: <AUTH_ID>" \
  -H "Authorization: ${CORTEX_API_KEY}") \
  && crtx_url=$(echo $crtx_resp | jq -r ".signed_url") \
  && crtx_file=$(echo $crtx_resp | jq -r ".file_name") \
  && curl -o $crtx_file $crtx_url
```

### Replace the placeholders

* `CORTEX_API_KEY`: Your API key
* `<CORTEX_API_URL>`: Your tenant API base URL
* `<AUTH_ID>`: Your API key ID value
* `<OS>`: Your operating system — `linux`, `darwin`, or `windows`
* `<ARCH>`: Your system architecture — such as `amd64` or `arm64`

For credential configuration options, see [Authenticate credentials](authenticate-credentials.md).

### How the script works

The script:

1. Requests a signed download link from Cortex Cloud for the latest release matching your OS and architecture.
2. Uses `jq` to extract the signed URL and binary filename.
3. Downloads the binary from the signed URL.
