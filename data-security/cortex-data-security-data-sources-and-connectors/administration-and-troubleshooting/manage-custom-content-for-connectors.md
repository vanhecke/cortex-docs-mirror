---
description: >-
  Understand how to manage custom content for connectors in Cortex Data
  Security.
---

# Manage custom content for connectors

Cortex Data Security is transitioning to a unified connector experience that consolidates all vendor security capabilities, including log ingestion, automation, and threat intelligence, into a single entry in the catalog. Within a connector, these individual services are referred to as sub-capabilities (integrations).

### Availability

The method for managing custom content depends on your onboarding date and the implementation status of the specific vendor:

* **New customers (onboarded after July 26, 2026)**: Your entire catalog follows the unified connector experience. To create custom content based on any existing service in the catalog, you must use the external management workflow (GitHub and the SDK).
* **Existing customers (onboarded before July 26, 2026)**:
  * **Unified connectors**: These represent a simplified onboarding experience for your tenant and do not support custom content.
  * **Legacy integrations**: To create custom content, you must continue to use the **Duplicate** and **View Source** options for original Marketplace integrations, which remain fully supported using the built-in editor in Cortex Data Security.

### Duplicate and view source code

The method for managing source code depends on whether you are duplicating a legacy integration or a sub-capability within a connector:

* **Legacy integrations**: You can continue to use the **Duplicate** and **View Source** options directly within Cortex Data Security. Upon duplication, the item transitions to a custom content status, and you can modify the source code using the built-in editor.
*   **Connector sub-capabilities (integrations)**: The built-in editor is not supported for duplicating or expanding existing sub-capabilities. To view the source code of a sub-capability or to duplicate it as custom content, you must perform the manual flow using GitHub and the `demisto-sdk`.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><h4>Note</h4><p>The built-in editor remains fully supported for creating new custom integrations from scratch.</p></div>

### External management workflow

When you select **Duplicate** or **View Source** for a sub-capability (integration) on the **Data Sources & Integrations** page, Cortex Data Security provides the names of all the connector's sub-capabilities (integrations) so you can select the one relevant to you. You will need this name to locate the relevant files in the official repository.

#### **Option 1: View source in GitHub**

If you only need to review the code without making changes:

1. Copy the **Integration Name** provided for the sub-capability (integration) on the **Data Sources & Integrations** page in Cortex Data Security.
2. Navigate to the official [Cortex Content GitHub Repository](https://github.com/demisto/content).
3. Search for the integration folder under the `Packs/` directory using the name you copied (such as `Packs/<PackName>/Integrations/<IntegrationName>/`).
4. Review the `YAML` and `Python/PowerShell` files directly in the repository.

#### **Option 2: Duplicate and modify using the SDK**

To modify an existing sub-capability (integration) and upload it as custom content, you must use the SDK.

{% hint style="warning" %}
#### Important

**Recommended AI-assisted workflow**: It is recommended to use the [upload-custom-integration skill](https://github.com/demisto/content/blob/master/.ai/skills/upload-custom-integration/SKILL.md) to complete this procedure by copying the skill to an agentic AI coding assistant. The skill is tool-agnostic, is compatible with any agentic AI coding assistant, and provides step-by-step guidance through the entire workflow.
{% endhint %}

{% hint style="warning" %}
#### Prerequisite

Before starting, ensure you have:

* [Python 3.10](https://www.python.org/downloads/) or higher installed on your workstation.
* [Git](https://git-scm.com/install/) installed and configured with access to GitHub.
* Cortex Data Security credentials (Instance Administrator privileges required).
{% endhint %}

**Step 1: Install or update demisto-sdk**

You need `demisto-sdk` version 1.39.10 or later.

1.  Install or upgrade `demisto-sdk`:

    ```bash
    pip install --upgrade demisto-sdk
    ```
2.  Check the installed version:

    ```bash
    demisto-sdk --version
    ```
3.  Confirm that the `upload-custom-integration` command is available:

    ```bash
    demisto-sdk upload-custom-integration --help
    ```

For full installation instructions and system requirements, see [Install Demisto SDK](https://app.gitbook.com/s/nozw5MT5S8KZD2eF8roV/demisto-sdk-guide/install-demisto-sdk).

**Step 2: Get a local copy of the content repository**

{% hint style="info" %}
#### Note

If you plan to contribute your changes back to `demisto/content` with a pull request, fork the repository instead of cloning it. See the [Contributing guide](https://xsoar.pan.dev/docs/contributing/contributing).
{% endhint %}

*   **If you don't have a local copy**, clone the repository using SSH or HTTPS:

    ```bash
    # SSH
    git clone git@github.com:demisto/content.git

    # HTTPS
    git clone https://github.com/demisto/content.git
    ```
*   **If you already have a local copy**, update it:

    ```bash
    cd content
    git checkout master
    git pull origin master --rebase
    ```

**Step 3: Configure your Cortex Data Security credentials**

`demisto-sdk` reads your credentials from a `.env` file in the root of your local content repository (`content/.env`).

1. In Cortex Data Security, go to **Settings** → **Configurations**, and search for **API Keys**.
2.  Get the API URL (`DEMISTO_BASE_URL`): Click **Copy API URL** and save the URL.

    Use the copied URL, not the URL in your browser's address bar.
3. Get an API key (`DEMISTO_API_KEY`):
   1. Click **New Key**.
   2. Set **Key Type** to **Standard**.
   3. Set **Role** to **Instance Administrator**.
   4.  Click **Generate**, and then copy the key.

       The key is shown only once. Save it before you close the window.
4. Get the API key ID (`XSIAM_AUTH_ID`): Close the window. In the **API Keys** table, find the row for your new key and copy the number in the **ID** column (for example, `4`).
5.  Create `content/.env` and add the three values you copied:

    ```bash
    DEMISTO_BASE_URL=<API URL>
    DEMISTO_API_KEY=<API key>
    XSIAM_AUTH_ID=<API key ID>
    ```

    For example:

    ```bash
    DEMISTO_BASE_URL=https://api-mytenant.xdr.us.paloaltonetworks.com
    DEMISTO_API_KEY=XXXXXXXXXXXXXXXXXXXXXX
    XSIAM_AUTH_ID=4
    ```

For more about these variables, see [Set up Demisto SDK environment variables](https://app.gitbook.com/s/nozw5MT5S8KZD2eF8roV/demisto-sdk-guide/install-demisto-sdk/environment-variables-setup).

**Step 4: Duplicate the integration and rename it**

1. In your local repository, find the integration folder: `Packs/<PackName>/Integrations/<IntegrationName>/`.
2. Open the integration's YAML file in your code editor.
3.  Add `_copy` to the end of the `commonfields.id` and `name` values.

    For example:

    ```yaml
    # Before
    commonfields:
      id: PolarSecurity
    name: Polar Security

    # After
    commonfields:
      id: PolarSecurity_copy
    name: Polar Security_copy
    ```

    If either value is missing `_copy`, `demisto-sdk` stops the upload.
4. (Recommended) Add `_copy` to the `display` value too, so you can tell your copy apart from the original in Cortex Data Security.

{% hint style="warning" %}
#### Why the `_copy` marker is required

If your custom integration has the same ID as an official integration, every later attempt to install or update the pack that contains the official integration fails with a system error. The `_copy` marker keeps the IDs different.
{% endhint %}

**Step 5: Upload your custom integration**

Run `upload-custom-integration` with the path to your integration folder:

```bash
demisto-sdk upload-custom-integration -i 'Packs/<PackName>/Integrations/<IntegrationName>'
```

You can also pass the path to the YAML file instead of the folder:

```bash
demisto-sdk upload-custom-integration -i 'Packs/<PackName>/Integrations/<IntegrationName>/<IntegrationName>.yml'
```

A successful upload shows output similar to this:

```
Running Demisto-SDK CLI
Uploading Packs/MyPack/Integrations/MyIntegration/MyIntegration.yml to https://api-your-tenant...
UPLOAD SUMMARY:
SUCCESSFUL UPLOADS:
NAME                TYPE          PACK NAME     PACK VERSION
MyIntegration.yml   Integration   My Pack       1.0.0
```

**Step 6: Verify the upload in Cortex Data Security**

1. In Cortex Data Security, go to **Settings** → **Data Sources & Integrations**, and click **Add New**.
2. Find your integration. It has a **Custom** badge.
3. Click **Add** to configure your custom integration.

### Troubleshooting

#### Upload fails with a missing `_copy` marker error

If the YAML file is missing the `_copy` marker, `demisto-sdk` blocks the upload to prevent an ID conflict with an official integration, and shows an error similar to this:

```
Invalid value: Integration field(s) missing the '_copy' marker: commonfields.id = 'MyIntegration' and name = 'MyIntegration'
```

To fix it, open the integration's YAML file, add `_copy` to the end of the `commonfields.id` and `name` values, and upload again.

#### Upload without the `_copy` marker (not recommended)

The `--force-id` flag lets you upload an integration whose ID doesn't have the `_copy` marker.

{% hint style="danger" %}
#### Warning

Use `--force-id` only if you're an advanced administrator who maintains custom IDs outside the official packs. Before you use it, make sure that your ID:

* Doesn't match the ID of the original integration.
* Doesn't match the ID of any integration published on Marketplace.
{% endhint %}

To upload without the `_copy` marker, add `--force-id` to the upload command:

```bash
demisto-sdk upload-custom-integration -i <path> --force-id
```

`demisto-sdk` shows this warning and then uploads:

```
[WARNING] Uploading custom content without the '_copy' marker risks conflicting with official system pack IDs... Proceeding because --force-id was explicitly set.
```
