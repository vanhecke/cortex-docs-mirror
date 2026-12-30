# Create the Azure app registration

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Cloud service provider (CSP) onboarding > Outpost onboarding > Working with custom outposts > Bring your own Azure app registration (BYOA) > Create the Azure app registration
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/create-the-azure-app-registration
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/create-the-azure-app-registration
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/create-the-azure-app-registration
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/cloud-service-provider-csp-onboarding/outpost-onboarding/working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/create-the-azure-app-registration
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/onboard-and-configure/csp-onboarding/outpost-onboarding/working-with-custom-outposts/bring-your-own-azure-app-registration-byoa/create-the-azure-app-registration
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR, Cortex Data Security
Products: cortex-xsiam, data-ingestion, onboarding
Summary: For Azure outposts with your own app registration (BYOA): create the Entra ID app registration and its service principal, with the shell script or in the Azure portal, and record the IDs for the wizar
Part: 2 of 3

## With a shell script (recommended)

Run a [helper shell script](the-shell-script-for-azure-app-registration.md) called `setup-byo-app-registration.sh` that creates the app registration, creates its service principal, and grants the Terraform runner the ownership it needs to attach federated identity credentials later.

> **Note:** **Note:** This approach is the preferred alternative to creating the app registration manually in the Azure portal because it completes the required actions in a single command and prevents the most common deployment failures.

### Shell script step 1: Decide what the script provisions

What you decide to provision determines the prerequisites, the script arguments, and the items you will need to provide to the Cortex XSIAM wizard. Choose between:

* **App registration only.** The script creates the app registration and its service principal. Cortex creates the scanner managed identities (UAMIs) for you during outpost deployment. This is the default and the right choice for most organizations.
* **App registration and scanner managed identities.** The script creates the app registration and its service principal, and also creates scanner UAMIs (agentless, DSPM, registry, serverless, and proxy) in a resource group that you specify. The script grants the Terraform runner the role assignment it needs to attach the UAMI federated identity credentials. Choose this configuration when your governance policies require that managed identities live in a customer-owned resource group with your own naming conventions, instead of in a Cortex-created resource group. The script always creates all the scanner UAMIs. If you create the UAMIs manually instead, create all of them, including the proxy UAMI, even if you set **Outpost networking** to **Egress routing off**.

Later, when [running the script](#shell-script-step-5-run-the-helper-shell-script-terminal), you determine what to provision by adding or omitting certain command flags and arguments.

### Shell script step 2: Before you begin

Before you run the script, confirm that the prerequisites are met. Skipping any of these prerequisites causes the script to fail or causes a later `terraform apply` to fail.

#### Always required

These prerequisites are required whenever you run the script, regardless of what you are provisioning.

* **Azure CLI:** Version 2.x or later, installed on your workstation. The script runs on macOS, Linux, and Windows (via Git Bash or WSL2).
* **Entra ID role:** The identity that runs the script must hold the built-in `Application Developer` role on the tenant where the app registration lives. By default any user can register applications, but if your tenant has disabled user registration, an administrator must grant you this role.
*   **Terraform runner object ID:** The object ID (a GUID) of the identity that runs `terraform apply` for this outpost. This is almost always a service principal, not a human user. You will retrieve the object ID in [Step 3](#shell-script-step-3-look-up-the-terraform-runner-object-id-terminal-azure-cli).

    > **Note:**
> **Note:** Do not confuse the object ID with the client ID. They are both GUIDs, both are returned by the Azure CLI, and they are not interchangeable.

* **Entra ID tenant:** The tenant where you want the app registration to live. This is usually your home tenant, not the tenant that hosts the monitored subscription. The script creates the app registration in whichever tenant your Azure CLI session is signed in to, so signing in to the correct tenant when you perform [Step 4](#shell-script-step-4-sign-in-to-the-correct-entra-id-tenant-terminal-azure-cli) is critical.

#### Also required when creating scanner managed identities

These permissions are required when you also use the script to create scanner managed identities.

* **Azure RBAC roles:** The identity that runs the script must hold either `Owner` on the target subscription, or `Contributor` plus `User Access Administrator` on the target subscription, or the equivalent least-privilege combination on a pre-created resource group. For the least-privilege option, see the script's `README.md`.
* **Subscription, resource group, and region:** The Azure subscription ID where the UAMIs go, the name of the resource group to hold them (the script creates the group if it does not exist), and the Azure region for that resource group (for example, `australiaeast` or `eastus`). Create the identities in the outpost subscription and the same Entra ID tenant. The resource group name must be 2 to 90 characters, start with a letter or digit, and contain only letters, digits, hyphens, and underscores. Terraform rejects identities that do not meet these requirements when you deploy the outpost, after the script has already created them.

### Shell script step 3: Look up the Terraform runner object ID (terminal, Azure CLI)

The script needs the object ID of the identity that runs `terraform apply` so that it can add that identity as an owner of the new app registration. Open a terminal and run one of the commands below, depending on whether the runner is a service principal or your own user account.

For a service principal (the typical production case):

```sh
az ad sp show --id <sp-client-id> --query id -o tsv
```

For your own user account (testing only):

```sh
az ad signed-in-user show --query id -o tsv
```

Copy the GUID that the command returns. This is the value you will pass to the script in [Step 5](#shell-script-step-5-run-the-helper-shell-script-terminal) as the `--tf-runner-object-id` argument.

### Shell script step 4: Sign in to the correct Entra ID tenant (terminal, Azure CLI)

The script creates the app registration in whichever tenant your Azure CLI session is currently signed in to, so you must sign in to the tenant where the app registration is meant to live. This is usually your home tenant, not the monitored subscription's tenant. If you are also creating scanner managed identities, the same tenant must host the target subscription.

In the same terminal, run:

```sh
az login --tenant <your-tenant-id>
```

After the browser flow completes, verify that the active session is on the correct tenant:

```sh
az account show --query tenantId -o tsv
```

If you are also creating scanner managed identities, set the active subscription to the one where the UAMIs go:

```sh
az account set --subscription <uami-subscription-id>
```

### Shell script step 5: Run the helper shell script (terminal)

The helper shell script is called `setup-byo-app-registration.sh` and can be copied/pasted from [The shell script for Azure app registration](the-shell-script-for-azure-app-registration.md). A detailed technical reference in the format of a README is also available at that link.

Run the script with the arguments for the provisioning you choose. Use the form for app registration only, or the form for app registration plus scanner managed identities. The script prints progress messages to the terminal as each action completes.

Change into the directory where you created the script, such as:

```sh
cd <customer_managed>/app_registration/
```

#### To create the app registration only

Pass the required arguments: A unique display name for the new app registration, and the Terraform runner object ID you retrieved in [Step 3](#shell-script-step-3-look-up-the-terraform-runner-object-id-terminal-azure-cli).

```sh
./setup-byo-app-registration.sh \
  --app-name <app-display-name> \
  --tf-runner-object-id <tf-runner-object-id>
```

For example:

```sh
./setup-byo-app-registration.sh \
  --app-name cortex-scan-platform-my-subscription \
  --tf-runner-object-id 12345678-1234-1234-1234-123456789abc
```

The script:

* Creates a multi-tenant app registration.
* Creates its service principal.
* Adds the Terraform runner as an owner of the app registration. The Terraform runner is the identity that you pass to the script with the required `--tf-runner-object-id` argument each time you run it. This is the production path. Without it, the `terraform apply` fails on the first FIC create with HTTP 403: "Insufficient privileges."

#### To also create the scanner managed identities

Pass the same required arguments as for the app-registration-only form, plus the `--add-uamis` flag and additional required arguments that tell the script where to create the UAMIs.

```sh
./setup-byo-app-registration.sh \
  --app-name <app-display-name> \
  --tf-runner-object-id <tf-runner-object-id> \
  --add-uamis \
  --uami-subscription <uami-subscription-id> \
  --uami-resource-group <uami-resource-group-name> \
  --uami-location <azure-region>
```

For example:

```sh
./setup-byo-app-registration.sh \
  --app-name cortex-scan-platform-my-subscription \
  --tf-runner-object-id 12345678-1234-1234-1234-123456789abc \
  --add-uamis \
  --uami-subscription 3ee44654-9e52-41a0-82ca-f5d5956452d6 \
  --uami-resource-group cortex-outpost-rg \
  --uami-location australiaeast
```

The script does everything the app-registration-only form does, and then:

* Creates the scanner UAMIs in your resource group.
* Grants the Terraform runner `Managed Identity Contributor` on that resource group.
* Grants the new app registration's service principal `Managed Identity Operator` on the same resource group. The second role grant is what allows Cortex's scanner dispatcher to attach your UAMIs to scanner VMs at scan time.

> **Note:** **Note:** Adding scanner managed identities also activates the **Bring Your Own Scanner Managed Identities** toggle in the Cortex XSIAM wizard, which you will encounter when deploying the outpost.

#### Optional argument for scanner managed identities

When you create scanner managed identities, you can also pass an optional argument to customize the UAMI names.

| Argument | Default | What it does |
| --- | --- | --- |
| `--uami-name-prefix <PREFIX>` | `cortex` | Sets the prefix for UAMI names. Each UAMI is named `<prefix>-<role>`, for example `cortex-agentless` or `myorg-dspm`. |

#### If the script fails

If any step fails, the script automatically rolls back everything it created in this run, so that you can fix the issue and rerun the script from a clean state.

For full details on flags, rollback behavior, manual rollback after a successful run, and troubleshooting, see:

* [Custom outpost troubleshooting](../custom-outpost-troubleshooting.md).
* The `README.md` file in the `.tar.gz` bundle that contains the script.

### Shell script step 6: Copy the script output (terminal, editor)

When the script finishes, it prints a block of IDs to the terminal. In this step, you copy these IDs, which you will paste into the **Bring Your Own Scanner Managed Identities** fields of the outpost wizard when you create the outpost. Keep the terminal output open, or save the lines to a temporary file, until you create the outpost.

These IDs form the link between your new app registration (and UAMIs, if you created them) and the outpost.

| Returned ID | Corresponding outpost creation wizard field | When returned |
| --- | --- | --- |
| `customer_app_client_id` | Application (Client) ID | Yes |
| `customer_sp_object_id` | Service Principal Object ID | Yes |
| `customer_uami_agentless_id` | Agentless Disk Scanner Resource ID | Returned if you created scanner managed identities |
| `customer_uami_dspm_id` | DSPM Scanner Resource ID | Returned if you created scanner managed identities |
| `customer_uami_registry_id` | Registry Scanner Resource ID | Returned if you created scanner managed identities |
| `customer_uami_serverless_id` | Serverless Scanner Resource ID | Returned if you created scanner managed identities |
| `customer_uami_proxy_id` | Egress Proxy Resource ID | Returned if you created scanner managed identities |

### What's next?

Your app registration is ready to use, along with your scanner managed identities if you created them.

Next, create the outpost and enter the IDs in the wizard. For a custom outpost, see [Step 2. Configure global settings](../create-a-custom-outpost.md) in **Create a custom outpost**. For a standard outpost, see [Use your own app registration with a standard outpost](../../working-with-custom-outposts.md).

