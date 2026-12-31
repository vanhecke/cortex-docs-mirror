# Set up restrictions prevention profiles
> Configure restrictions prevention profiles to control executable activity on endpoints in Cortex.
Applies to: XSIAM XDR CLOUD-RT
src: cortex-xsiam/protect-your-endpoints/endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-restrictions-prevention-profiles, cortex-xdr/protect-your-endpoints/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-restrictions-prevention-profiles, cortex-cloud-runtime-security/endpoint-security/install-and-manage-endpoints/set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-restrictions-prevention-profiles

Restriction prevention profiles limit the locations from which executables can run on an endpoint.

**Windows**

By default, the Cortex XDR agent receives a default profile that contains a pre-defined configuration for each restriction capability. The default setting for each capability is shown in parentheses in the user interface. To fine-tune your restrictions prevention policy, you can override the default configuration of each capability as follows. For each setting that you override, clear the **Use Default** option, and select the setting of your choice.

* **Block:** Block file execution.
* **Notify:** Allow file execution, but notify the user that the file is attempting to run from a suspicious location. The Cortex XDR agent also reports the event to Cortex.
* **Report:** Allow file execution, but report it to Cortex.
* **Disabled:** Disable the module, and do not analyze or report execution attempts from restricted locations.

[only CLOUD-RT]

Example 136.

[/only]

To customize the configuration for specific Cortex XDR agents, configure a new restrictions prevention profile and assign it to one or more policy rules. You can restrict files from running from specific local folders, or from removable media.

1. Add a new profile and define basic settings.
   1.  From Cortex, select **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Profiles**. Click **+Add Profile**, and select whether to create a new profile or import a profile from a file.

[shared B0063]

   2. Select the **Windows** platform, and **Restrictions** as the profile type.
   3. Click **Next**.
   4. For **Profile Name**, enter a unique name for the profile. The name can contain only letters, numbers, or spaces, and must be no more than 30 characters. The name will be visible from the list of profiles when you configure a policy rule.
   5. For **Description**, to provide additional context for the purpose or business reason for creating the profile, enter a profile description. For example, you might include a case identification number or a link to a help desk ticket.
2.  Configure **Executable Files** to restrict file execution to pre-defined locations.

[shared B0065]

- Block

- Notify

- Report

- Disabled

| When the Cortex XDR agent detects execution of files from outside the pre-defined locations, it performs the configured action.

- To add files or folders to the **Block List**, click **+Add**, enter the path, and press Enter. To add more files or folders, click **+Add** again.

- You can use a wildcard to match a partial name for the folder and environment variables.

- Use **`?`** to match any single character, or _to match any string of characters._

- _To match a folder, you must terminate the path with * to match all files in the folder (for example, `c:\temp`_).

- To add files or folders to the **Allow List**, define a list on the **Legacy Agent Exceptions** page.

|
3.  Configure **Network Location Files** to restrict access to all network locations except for explicitly trusted ones.

[shared B0065]

- Block

- Notify

- Report

- Disabled

| When the Cortex XDR agent detects execution of files from network locations that are not trusted, it performs the configured action.
To add files or folders to the **Allow List**, define a list on the **Legacy Agent Exceptions** page.
|
4.  Configure **Removable Media Files** to restrict file execution launched from external drives that are attached to endpoints in your network.

[shared B0065]

- Block

- Notify

- Report

- Disabled

| When the Cortex XDR agent detects execution of files from removable media,it performs the configured action.
To add files or folders to the **Allow List**, define a list on the **Legacy Agent Exceptions** page.
|
5.  Configure **Optical Drive Files** to restrict file execution launched from optical disc drives that are attached to endpoints in your network.

[shared B0065]

- Block

- Notify

- Report

- Disabled

| When the Cortex XDR agent detects execution of files from an optical disc drive, it performs the configured action.
To add files or folders to the **Allow List**, define a list on the **Legacy Agent Exceptions** page.
|
6.  Configure **Custom Prevention Rules**.

[shared B0065]

- Enabled

- Disabled

| When user-defined BIOC prevention rules are present in the system, you can enable them here. Ensure that the user-defined BIOC prevention rules that you want to enable only contain the following:
**Investigation types:**

- file_event

- process_execution

- remote_code_execution

- network_event

- windows_event_log

- module_event

**Subtypes:**

- file_event

- network_event

- registry_event

- windows_event_log

Other event subtypes are not supported here, and rules containing them will not be available for selection.
**Note**
Configure custom BIOC prevention rules here:
**Detection &#x26; Threat Intel** → **Detection Rules** → **BIOC**
|
7.  Configure **Custom Indicator Prevention Rules**.

    If you want to create custom indicator rules for prevention purposes, you enable their use here in the profile, and then create them in the **Detection & Threat Intel** area of Cortex.

### Notice
A Threat Intel Management (TIM) license is required for this feature.

[shared B0065]

- Enabled

- Disabled

| When user-defined prevention Indicator Rules are present in the system, you can enable them here.
**Note**
Configure this as follows:
1. Prepare this restriction profile first, make a note of its name for later, and set it to **Enabled**.
2. Prepare the prevention Indicator Rule (go to **Detection &#x26; Threat Intel** → **Indicator Rules**, ensuring to select **Prevention** when creating the rule), and while preparing it, map it to your restriction profile.
|
8. To save the profile, click **Create**.

What to do next

[only XSIAM CLOUD-RT]

[shared B0022]

[/only]

[only XDR]

If you are ready to apply your new profile to endpoints, you do this by adding it to a policy rule. If you still need to define other profiles, you can do this later. During policy rule creation or editing, you select the endpoints to which to assign the policy.

[/only]

**macOS**

[only XSIAM CLOUD-RT]

1. Add a new profile and define basic settings.
   1.  From Cortex, select **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Profiles**. Click **+Add Profile**, and select whether to create a new profile or import a profile from a file.

[/only]

[only XDR]

1. Add a new profile and define basic settings.
   1.  From Cortex XDR, select **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Profiles**. Click **+Create new**, and select whether to create a new profile or import a profile from a file.

[/only]

[shared B0063]

[only XSIAM CLOUD-RT]

   2. Select the **macOS** platform, and **Restrictions** as the profile type.
   3. Click **Next**.
   4. For **Profile Name**, enter a unique name for the profile. The name can contain only letters, numbers, or spaces, and must be no more than 30 characters. The name will be visible from the list of profiles when you configure a policy rule.
   5. For **Description**, to provide additional context for the purpose or business reason for creating the profile, enter a profile description. For example, you might include a case identification number or a link to a help desk ticket.
2.  Configure **Custom Prevention Rules**.

[/only]

[only XDR]

   2. Select the **macOS** platform, and **Restrictions** as the profile type.
   3. Click **Next**.
2. Define the **General Information**
   1. For **Profile Name**, enter a unique name for the profile. The name can contain only letters, numbers, or spaces, and must be no more than 30 characters. The name will be visible from the list of profiles when you configure a policy rule.
   2. For **Description**, to provide additional context for the purpose or business reason for creating the profile, enter a profile description. For example, you might include a case identification number or a link to a help desk ticket.
3.  Configure **Custom Prevention Rules**.

[/only]

[shared B0065]

- Enabled

- Disabled

| When user-defined BIOC prevention rules are present in the system, you can enable them here. Ensure that the user-defined BIOC prevention rules that you want to enable only contain the following:
**Investigation types:**

- file_event

- process_execution

- remote_code_execution

- network_event

- windows_event_log

- module_event

**Subtypes:**

- file_event

- network_event

- registry_event

- windows_event_log

[only XSIAM CLOUD-RT]

Other event subtypes are not supported here, and rules containing them will not be available for selection.
**Note**
Configure custom BIOC prevention rules here:
**Detection &#x26; Threat Intel** → **Detection Rules** → **BIOC**
|
3.  Configure **Custom Indicator Prevention Rules**.

[/only]

[only XDR]

Other event subtypes are not supported here, and rules containing them will not be available for selection.
**Note**
Configure custom BIOC prevention rules here:
**Detection &#x26; Threat Intel** → **Detection Rules** → **BIOC**
|
4.  Configure **Custom Indicator Prevention Rules**.

[/only]

    If you want to create custom indicator rules for prevention purposes, you enable their use here in the profile, and then create them in the **Detection & Threat Intel** area of Cortex.

### Notice
A Threat Intel Management (TIM) license is required for this feature.

[shared B0065]

- Enabled

- Disabled

[only XSIAM CLOUD-RT]

| When user-defined prevention Indicator Rules are present in the system, you can enable them here.
**Note**
Configure this as follows:
1. Prepare this restriction profile first, make a note of its name for later, and set it to **Enabled**.
2. Prepare the prevention Indicator Rule (go to **Detection &#x26; Threat Intel** → **Indicator Rules**, ensuring to select **Prevention** when creating the rule), and while preparing it, map it to your restriction profile.
|
4. To save the profile, click **Create**.

[/only]

[only XDR]

| When user-defined prevention Indicator Rules are present in the system, you can enable them here.
**Note**
Configure this as follows:
1. Prepare this restriction profile first, make a note of its name for later, and set it to **Enabled**.
2. Prepare the prevention Indicator Rule (go to **Detection &#x26; Threat Intel** → **Indicator Rules**, ensuring to select **Prevention** when creating the rule), and while preparing it, map it to your restriction profile.
|
5. To save the profile, click **Create**.

[/only]

What to do next

[only XSIAM CLOUD-RT]

[shared B0022]

[/only]

[only XDR]

If you are ready to apply your new profile to endpoints, you do this by adding it to a policy rule. If you still need to define other profiles, you can do this later. During policy rule creation or editing, you select the endpoints to which to assign the policy.

[/only]

**Linux**

[only XSIAM CLOUD-RT]

1. Add a new profile and define basic settings.
   1.  From Cortex, select **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Profiles**. Click **+Add Profile**, and select whether to create a new profile or import a profile from a file.

[/only]

[only XDR]

1. Add a new profile and define basic settings.
   1.  From Cortex XDR, select **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Profiles**. Click **+Create new**, and select whether to create a new profile or import a profile from a file.

[/only]

[shared B0063]

   2. Select the **Linux** platform, and **Restrictions** as the profile type.
   3. Click **Next**.
   4. For **Profile Name**, enter a unique name for the profile. The name can contain only letters, numbers, or spaces, and must be no more than 30 characters. The name will be visible from the list of profiles when you configure a policy rule.
   5. For **Description**, to provide additional context for the purpose or business reason for creating the profile, enter a profile description. For example, you might include a case identification number or a link to a help desk ticket.
2.  Configure **Custom Prevention Rules**.

[shared B0065]

- Enabled

- Disabled

| When user-defined BIOC prevention rules are present in the system, you can enable them here. Ensure that the user-defined BIOC prevention rules that you want to enable only contain the following:
**Investigation types:**

- file_event

- process_execution

- remote_code_execution

- network_event

- windows_event_log

- module_event

**Subtypes:**

- file_event

- network_event

- registry_event

- windows_event_log

Other event subtypes are not supported here, and rules containing them will not be available for selection.
**Note**
Configure custom BIOC prevention rules here:
**Detection &#x26; Threat Intel** → **Detection Rules** → **BIOC**
|
3.  Configure **Custom Indicator Prevention Rules**.

    If you want to create custom indicator rules for prevention purposes, you enable their use here in the profile, and then create them in the **Detection & Threat Intel** area of Cortex.

### Notice
A Threat Intel Management (TIM) license is required for this feature.

[shared B0065]

- Enabled

- Disabled

| When user-defined prevention Indicator Rules are present in the system, you can enable them here.
**Note**
Configure this as follows:
1. Prepare this restriction profile first, make a note of its name for later, and set it to **Enabled**.
2. Prepare the prevention Indicator Rule (go to **Detection &#x26; Threat Intel** → **Indicator Rules**, ensuring to select **Prevention** when creating the rule), and while preparing it, map it to your restriction profile.
|
4. To save the profile, click **Create**.

What to do next

[only XSIAM CLOUD-RT]

[shared B0022]

[/only]

[only XDR]

If you are ready to apply your new profile to endpoints, you do this by adding it to a policy rule. If you still need to define other profiles, you can do this later. During policy rule creation or editing, you select the endpoints to which to assign the policy.

**CaaS**

1. Add a new profile and define basic settings.
   1.  From Cortex XDR, select **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Profiles**. Click **+Create new**, and select whether to create a new profile or import a profile from a file.

[shared B0063]

   2. Select the **CaaS** platform, and **Restrictions** as the profile type.
   3. Click **Next**.
2. Define the **General Information**
   1. For **Profile Name**, enter a unique name for the profile. The name can contain only letters, numbers, or spaces, and must be no more than 30 characters. The name will be visible from the list of profiles when you configure a policy rule.
   2. For **Description**, to provide additional context for the purpose or business reason for creating the profile, enter a profile description. For example, you might include a case identification number or a link to a help desk ticket.
3.  Configure the **Altered Binary Execution Restriction** to ensure that only original, unaltered ELF binaries that are present when a container is initialized are allowed to execute. Supported from Cortex XDR agent 9.2 and above.

[shared B0065]

- Disabled

- Report

- Block

| When disabled (Default) the agent takes no action and allows the binary to run.
Report allows the binary to run, but generates a Medium severity alert in the management console.
Blocking prevents the binary from executing and generates a Medium severity alert.
|
4. To save the profile, click **Create**.

What to do next

If you are ready to apply your new profile to endpoints, you do this by adding it to a policy rule. If you still need to define other profiles, you can do this later. During policy rule creation or editing, you select the endpoints to which to assign the policy.

[/only]

**Serverless Function**

The profile configuration for serverless functions provides runtime protection across processes, networking and file type resources in your cloud environment.

The configuration of each of the resources is based on allow/deny lists.

* Denied list (default): The system allows all resources to go through.
* Denied with exceptions: The system allows all resources to go through except those specified in the list.
* Allowed list : The system denies all resources to go through.
* Allowed with exceptions: The system denies all resources to go through except those specified in the list.

1. Add a new profile and define basic settings.
   1.  From Cortex, select **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Profiles**. Click **+Add Profile**, and select whether to create a new profile or import a profile from a file.

[shared B0063]

   2. Select the **Serverless Function** platform, and **Restrictions** as the profile type and then click **Next**.
   3. For **Profile Name**, enter a unique name for the profile. The name can contain only letters, numbers, or spaces, and must be no more than 30 characters. The name will be visible from the list of profiles when you configure a policy rule.
   4. For **Description**, to provide additional context for the purpose or business reason for creating the profile, enter a profile description.
2.  Configure **Restrictions**.

[only XSIAM]

| Item | Method | Setting details |
|---|---|---|
| Process List | Allowed list
Denied list
| Add process |
| Networking | Allowed list
Denied list
| |
| Listing Ports | | Add ports |
| Outbound Internet Ports | | Add ports |
| Outbound IPs | | Add IPs |
| Domains | | Add domains |
| Files & Folders | Allowed list
Denied list
| Add file paths and/or folders |

[/only]

[only XDR CLOUD-RT]

| Item | Method | Setting details |
|---|---|---|
| Process List | Allowed list
Denied list
| Add process
**Example 137. **null
|
| Networking | Allowed list
Denied list
| |
| Listing Ports | | Add ports
**Example 138. **null
|
| Outbound Internet Ports | | Add ports
**Example 139. **null
|
| Outbound IPs | | Add IPs
**Example 140. **null
|
| Domains | | Add domains
**Example 141. **null
|
| Files & Folders | Allowed list
Denied list
| Add file paths and/or folders
**Example 142. **null
|

[/only]

What to do next

[only XSIAM CLOUD-RT]

[shared B0022]

[/only]

[only XDR]

If you are ready to apply your new profile to endpoints, you do this by adding it to a policy rule. If you still need to define other profiles, you can do this later. During policy rule creation or editing, you select the endpoints to which to assign the policy.

[/only]
