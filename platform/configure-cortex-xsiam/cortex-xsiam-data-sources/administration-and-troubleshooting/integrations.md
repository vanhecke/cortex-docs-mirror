# Integrations
> Manage and configure integrations in Cortex.
Applies to: XSIAM DSPM AGENTIX
Topics: data-ingestion, automations-and-soar
Other versions: CLOUD-PM CLOUD-RT `../../../cases-and-issues/investigation-and-response/automation/integrations.md`; CLOUD-PM CLOUD-RT `../../../cortex-cloud-data-sources-and-connectors/administration-and-troubleshooting/integrations.md`; XDR `../../../configure-cortex-xdr/cortex-xdr-data-sources/administration-and-troubleshooting/integrations.md`; XDR `../../../detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/integrations.md`
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/administration-and-troubleshooting/integrations, data-security-documentation/cortex-data-security-data-sources-and-connectors/administration-and-troubleshooting/integrations, cortex-agentix/configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/administration-and-troubleshooting/integrations

[only XSIAM DSPM]

Integrations are mechanisms through which Cortex connects and communicates with other products. These integrations can be executed through REST APIs, webhooks, and other techniques. Integrations enable you to orchestrate and automate SOC operations.

### **Integrations installed from a content pack**

Integrations are included in content packs, which you download and install from Marketplace (go to Settings → **Configurations** → **Marketplace**). After you download and install a content pack that includes an integration, you need to configure the integration by adding an instance. You can have multiple instances of an integration, for example, to connect to different environments. Additionally, if you are an MSSP and have multiple tenants, you could configure a separate instance for each tenant.

[/only]

[only AGENTIX]

Use Cortex AgentiX integrations to connect and communicate with third-party security products. Integrations use REST APIs, webhooks, and other methods. They support SOC orchestration and automation.

### Install integrations from Marketplace content packs

Integrations are included in content packs, which you download and install from Marketplace (go to Settings → **Configurations** → **Marketplace**). After you download and install a content pack that includes an integration, you need to configure the integration by adding an instance. You can have multiple instances of an integration, for example, to connect to different environments.

[/only]

**Note:**
* Some integrations can be downloaded directly without having to initially download a content pack from Marketplace. For more information, see [Standard data sources](../standard-data-sources.md).
* In addition to content packs that you install from Marketplace, related content packs are automatically downloaded when you adopt playbooks or edit tasks that require content items such as scripts or integrations.

[only XSIAM DSPM]

Cortex comes out-of-the-box with integrations to help you onboard, such as:

[/only]

[only AGENTIX]

### Built-in Cortex AgentiX integrations

Cortex AgentiX includes integrations to support onboarding, including:

[/only]

*   Mail Sender

    Sends email notifications to users.
*   Generic Export Indicators Service

[only XSIAM]

    Provides an endpoint with a list of indicators as a service for the system indicators. For more information about how to set up the integration, see [Export indicators](../../../detect-investigate-and-respond-to-threats/threat-management/threat-intel-management/indicator-configuration/export-indicators.md).
*   Palo Alto Networks WildFire Reports

[/only]

[only DSPM AGENTIX]

    Provides an endpoint with a list of indicators as a service for the system indicators. For more information about how to set up the integration, see [Export indicators using the Generic Export Indicators Integration](../../../detect-investigate-and-respond-to-threats/threat-management/threat-intel-management/indicator-configuration/export-indicators.md).
*   Palo Alto Networks WildFire Reports

[/only]

    Generates a Palo Alto Networks WildFire PDF report. For more information, see [Palo Alto Networks WildFire Reports](https://xsoar.pan.dev/docs/reference/integrations/wild-fire-reports).
*   Rasterize

    Converts URLs, PDF files, and emails to an image file or PDF file. For more information, see [Rasterize](https://xsoar.pan.dev/docs/reference/integrations/rasterize).

[only XSIAM]

### **Create an integration in Cortex XSIAM**

You can create an integration by adding parameters, commands, arguments, and outputs as well as writing the necessary integration code. You should have a working Cortex XSIAM tenant and programming experience with Python.

1. Navigate to the Settings → **Data Sources & Integrations** page and click **+ Add New**.
2. In the **Add Data Source or Integrations** page, click **Create Integration** and select either **Import File** or **Create from Template**.
3. If you select **Import File** drag and drop or browse to and select the relevant integration file. If you select **Create from Template**, provide the integration code and settings.

[/only]

[only DSPM AGENTIX]

**Create an integration**

[/only]

[only DSPM]

You can create an integration, by adding parameters, commands, arguments, and outputs as well as writing the necessary integration code. You should have a working Cortex Cloud tenant and programming experience with Python.

1. Navigate to the Settings → **Data Sources & Integrations** page and click **+ Add New**.
2. In the **Add Data Source or Integrations** page click **Create Integration** and select either **Import File** or **Create from Template**.
3. If you select **Import File** drag and drop or browse to and select the relevant integration file. If you select **Create from Template**, provide the integration code and settings.

[/only]

[only AGENTIX]

You can create an integration by adding parameters, commands, arguments, and outputs, as well as writing the necessary integration code. You should have a working Cortex AgentiX tenant and programming experience with Python.

1. Navigate to the Settings → **Data Sources & Integrations** page and click **+ Add New**.
2. In the **Add Data Source or Integrations** page, click **Create Integration** and select either **Import File** or **Create from Template**.
3. If you select **Import File,** drag and drop or browse to and select the relevant integration file. If you select **Create from Template**, provide the integration code and settings.

[/only]

For more information about how to create an integration, including an example, see [Create an Integration](https://xsoar.pan.dev/docs/tutorials/tut-integration-ui).

[only XSIAM]

### **Configure an integration in Cortex XSIAM**

[/only]

[only DSPM]

**Configure an integration**

[/only]

[only AGENTIX]

### Configure an integration instance

[/only]

From the **Data Sources & Integrations** page, you can perform actions on an integration such as:

[only XSIAM]

| Action | Description |
|---|---|
| Add an instance | Configure an integration instance to connect and communicate with other products. For more information, see [Add an integration instance](integrations/add-an-integration-instance.md).
After configuring the instance, you can also enable/disable the integration instance, copy the instance, and view the integration fetch history.
|
| View the integration's source | View the integration settings and source code.
To access this functionality, select an integration from the table and click [icon: three dots dark].
|
| Edit the integration's source code | Edit the integration settings and source code. For more information about editing the integration's source code, see [Create an Integration](https://xsoar.pan.dev/docs/tutorials/tut-integration-ui).
**Note**
If the integration was installed from a content pack, you need to duplicate the integration before editing.
|
| Duplicate the integration | If you want to change the source code, and settings, or download the integration, you need to duplicate the integration.
To access this functionality, select an integration from the table and click [icon: three dots dark].
|
| Show integration commands | Show the commands the integration contains.
To access this functionality, select an integration from the table and click [icon: three dots dark].
|
| Delete an integration instance | Although you cannot delete an integration installed from a content pack (unless a duplicate), you can delete an integration instance by either right-clicking an instance and either selecting **Delete** or by right-clicking an instance and selecting **Settings** and then deleting from the settings configuration pane. |
| Set an integration instance to run always whenever the integration is called or on demand | For each integration instance, you have the option of setting the instance to be used only **On Demand**, when it is specified with the using argument in a playbook or the CLI. By default, the setting is **Always**, and the integration instance is used whenever the integration is called.

- **Always**: The instance executes automatically for any generic command executed without the using argument across playbooks, the War Room, and the interactive CLI.

- **On Demand**: The instance is excluded from automatic execution and will only trigger when explicitly targeted with the using argument.

Backward compatibility: Some older environments may retain legacy behavior where the **On Demand** (formerly **Do not use by default**) restriction applies only to CLI/War Room execution, allowing playbook tasks to still invoke the instance. To update your tenant configuration to enforce across playbooks, contact Customer Support.
|

### **Use integration commands in Cortex XSIAM**

[/only]

[only DSPM]

| Action | Description |
|---|---|
| Add an instance | Configure an integration instance to connect and communicate with other products. For more information, see [Add an integration instance](../../../cortex-cloud-data-sources-and-connectors/administration-and-troubleshooting/integrations/add-an-integration-instance.md). After configuring the instance, you can enable or disable it, copy it, and view its fetch history. |
| View the integration's source | View the integration settings and source code.
To access this functionality, select an integration from the table and click [icon: three dots dark].
|
| Edit the integration's source code | Edit the integration settings and source code. For more information about editing the integration's source code, see [Create an Integration](https://xsoar.pan.dev/docs/tutorials/tut-integration-ui).
**Note**
If the integration was installed from a content pack, you need to duplicate the integration before editing.
|
| Duplicate the integration | If you want to change the source code, and settings, or download the integration, you need to duplicate the integration.
To access this functionality, select an integration from the table and click [icon: three dots dark].
|
| Show integration commands | Show the commands the integration contains.
To access this functionality, select an integration from the table and click [icon: three dots dark].
|
| Delete an integration instance | Although you cannot delete an integration installed from a content pack (unless a duplicate), you can delete an integration instance by either right-clicking an instance and either selecting **Delete** or by right-clicking an instance and selecting **Settings** and then deleting from the settings configuration pane. |
| Set an integration instance to run always whenever the integration is called or on demand | For each integration instance, you have the option of setting the instance to be used only **On Demand**, when it is specified with the `using` argument in a playbook or the CLI. By default, the settings is **Always** and the integration instance is used whenever the integration is called. |

**Use integration commands**

[/only]

[only AGENTIX]

| Action | Description |
|---|---|
| Add an instance | Configure an integration instance to connect and communicate with other products. For more information, see [Add an integration instance](../../../configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/administration-and-troubleshooting/integrations/add-an-integration-instance.md).
After configuring the instance, you can also enable/disable the integration instance, copy the instance, and view the integration fetch history.
|
| View the integration's source | View the integration settings and source code.
To access this functionality, select an integration from the table and click [icon: three dots dark].
|
| Edit the integration's source code | Edit the integration settings and source code. For more information about editing the integration's source code, see [Create an Integration](https://xsoar.pan.dev/docs/tutorials/tut-integration-ui).
**Note**
If the integration was installed from a content pack, you need to duplicate the integration before editing.
|
| Duplicate the integration | If you want to change the source code, and settings, or download the integration, you need to duplicate the integration.
To access this functionality, select an integration from the table and click [icon: three dots dark].
|
| Show integration commands | Show the commands the integration contains.
To access this functionality, select an integration from the table and click [icon: three dots dark].
|
| Delete an integration instance | Although you cannot delete an integration installed from a content pack (unless a duplicate), you can delete an integration instance by either right-clicking an instance and either selecting **Delete** or by right-clicking an instance and selecting **Settings** and then deleting from the settings configuration pane. |
| Set an integration instance to run always whenever the integration is called or on demand | For each integration instance, you have the option of setting the instance to be used only **On Demand**, when it is specified with the `using` argument in a playbook or the CLI. By default, the settings is **Always** and the integration instance is used whenever the integration is called. |

### Run integration commands

[/only]

The command line interface (CLI) enables you to run system commands, integration commands, scripts, etc from the Cases War Room, Issues War Room, or Playground CLI. The CLI auto-complete feature allows you to find relevant commands, scripts, and arguments.

Cortex uses the "`!`" such as `!ad-create-user username=[name of user]`

Under each integration, you can view a list of commands.

**Note:**
Integration commands are only available when the integration instance is enabled. Some commands depend on a successful connection between Cortex and third-party integrations.

You can run the CLI commands in the Playground or in a case/issue War Room. The Playground is a non-production environment where you can safely develop and test automation scripts, APIs, commands, etc. It is an investigation area that is not connected to a live (active) investigation.

When running the command, the results are returned in the War Room or Playground and also in a JSON format in Context Data.

**Note:**
### Tip

In the Playground, you can clear the context data, if needed, which deletes everything in the Playground context data, but does not affect the actual issue or case. To clear the context, run `!DeleteContext all=yes'` from the CLI or click **Clear Context Data** while viewing the context data.
