# Secure your API landscape

Path: Cortex XDR Documentation > Protect your endpoints > Web and API Security (WAAS) > Secure your API landscape
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/protect-your-endpoints/web-and-api-security-waas/secure-your-api-landscape
Products: cortex-xdr
Summary: Discover, assess, monitor, and protect API traffic, endpoints, and specifications in Cortex XDR.
Part: 7 of 8


   * Click **Finished**.
   * Click the **Properties** tab.
7. Test the request/response and verify that the logs are sent to Cortex XDR. This can be verified by checking that the counter has increased. The scanned API endpoint metadata from f5-bigip is ready for investigation in the API inventory.

</details>

#### Agent-based protection

> **Note:** ### Note
>
> **Note:** Web and API Security (WAAS) profiles and policies are currently a Beta feature.

Cortex XDR can protect your workloads from various types of injection attacks, exploitation attempts, known vulnerabilities, automated tools, and more. In addition, your cloud workloads can be protected against evolving threats aggregated from commercial threat feeds, open-source threat feeds, and input from the Palo Alto Networks Unit 42 research team.

Web and API Security profiles provide comprehensive real-time detection and protection for web-based applications and APIs running on Linux-based workloads, to prevent cloud attacks. These profiles can be applied to policies for such workloads.

You can configure Cortex XDR to either monitor traffic for threats, or to actively block them. A fully configurable profile gives you the flexibility to protect your workloads based on specific needs for each type of threat.

Follow these steps to configure profiles and policies for cloud workloads:

1. Task 1: **Set up Web and API Security profiles**
2. Task 2: **Apply Web and API Security profiles to workloads**
3. (Optional) Task 3: Configure exception rules, such as **legacy exception rules** and **support exception rules**. **Disable prevention rules** for specific use cases.

The following table summarizes the workload protection features provided by Cortex XDR prevention profiles and policies:

| Module | Threat description |
| --- | --- |
| Advanced Threat Protection | Advanced Threat Protection (ATP) is a comprehensive security feature designed to detect, prevent, and respond to sophisticated Web and API threats, ensuring robust protection for workloads against evolving risks. |
| Authentication bypass | The Cortex XDR authentication bypass module protects against attacks that attempt to circumvent authentication controls through session manipulation, token exploitation, or credential abuse. |
| Automation tools | Cortex XDR detects and protects against automated tools or services that scrape website contents such as Scriptable headless web browsers, command line tools, or HTTP libraries. |
| Cross-Site Scripting (XSS) injection | Cortex XDR protects against XSS attacks, in which malicious JavaScript snippets are injected into otherwise benign and trusted websites. In such attacks, attackers try to trick the browser into switching to a JavaScript context and executing arbitrary code. |
| CVE exploits | Cortex XDR protects against exploitation attempts of known vulnerabilities (Common Vulnerabilities and Exposures (CVEs)). |
| Malformed Traffic | Cortex XDR identifies and protects against HTTP requests with anomalies that are not expected from common web browsers. |
| Injection attacks | Injection attacks are a form of attacks in which attackers attempt to insert malicious input into an application to manipulate its execution. For example, a code injection attack injects code which is interpreted by the application or other runtimes. Command and code payloads can either be injected as part of HTTP requests, or are included from local or remote files (also known as File Inclusion attacks). |
| Known bots | Cortex XDR can identify legitimate bots that properly declare their identity and purpose, such as search engine crawlers and authorized web indexers. These bots follow standard protocols and provide verifiable operator information, however some of them might cause undesirable behaviors, such as spam, and you might prefer to block such bots. |
| Offensive tools | Cortex XDR identifies offensive tools that scan web applications for known security vulnerabilities and misconfiguration, and exploit them. |
| Sensitive data exposure | Cortex XDR protects workloads from providing responses that could expose sensitive data found in critical system files, including password hashes (/etc/shadow), user account information (/etc/passwd), and private encryption keys. |
| SQL injection (SQLi) | Cortex XDR protects against SQLi attacks, which can occur when an attacker successfully inserts a malicious SQL query into the input fields of a web application. A successful attack can read sensitive data from the database, modify data in the database, or run arbitrary commands. |

**Limitations**

The following limitations currently exist for WAAS protection features:

* Only Linux kernel version 5.13 and later, and cgroup v2 are supported.
* The Linux kernel must be compiled with BPF support.
* K8s network policy is not enforced.
* Connections that were initiated before the XDR agent was started will not be inspected.
* Inspection size is limited to 128 KB
* In HTTP/2, XFF is only added when there is no existing XFF header.
* The following are not supported:
  * localhost interface
  * K8s pod traffic between containers within the same node
  * Multiple NICs on K8s nodes (only traffic using the default route is supported)
  * Direct HTTPS connection (end-to-end encryption)
  * Service-Mesh based communication
  * UDP-based communication, including HTTP/3 and QUIC
  * gRPC

**Set up Web and API Security profiles**

> **Note:** ### Note
>
> **Note:** Web and API Security profiles and policies are currently a Beta feature.

You can configure Web and API Security profiles to provide comprehensive real-time detection and protection for web-based applications and APIs running on Linux-based workloads. These profiles can be applied to policies for such workloads.

For each setting that you want to override, clear the corresponding option to **Use Default**, and then select the setting of your choice.

> **Note:** ### Note
>
> **Note:** In this profile, the **Report** options configure the workload to report the corresponding malicious applications or APIs to Cortex XDR, without blocking them. The **Disabled** options configure the workloads to neither analyze nor report the corresponding malware or behavior.

1. Add a new profile and define basic settings.
   1. From Cortex XDR, select **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Profiles**. Click **+Add Profile**, and select whether to create a new profile, or to import a profile from a file.
   2. Select the **Linux** platform, and **Web & API Security** as the profile type.
   3. Click **Next**.
   4. Enter a unique **Profile Name** for the profile. The name can contain only letters, numbers, or spaces, and must be no more than 30 characters. The name will be visible from the list of profiles when you configure a policy rule.
   5. (Optional) Enter a description that describes the intention or business purpose of the profile.
2.  Configure **Action Mode** options. If you choose **Enable**, you can then configure each item separately.

- Action Mode: Enable
- Action Mode: Disable
- XSS: Block
- XSS: Report
- XSS: Disable
- SQL Injection: Block
- SQL Injection: Report
- SQL Injection: Disable
- Injection Attacks: Block
- Injection Attacks: Report
- Injection Attacks: Disable
- CVE Exploits: Block
- CVE Exploits: Report
- CVE Exploits: Disable
- Sensitive Data Exposure: Block
- Sensitive Data Exposure: Report
- Sensitive Data Exposure: Disable
- Authentication Bypass: Block
- Authentication Bypass: Report
- Authentication Bypass: Disable
- Advanced Threat Protection: Block
- Advanced Threat Protection: Report
- Advanced Threat Protection: Disable
- Offensive Tools: Block
- Offensive Tools: Report
- Offensive Tools: Disable
- Malformed Traffic: Block
- Malformed Traffic: Report
- Malformed Traffic: Disable
- Automation Tools: Block
- Automation Tools: Report
- Automation Tools: Disable
- Known Bots: Block
- Known Bots: Report
- Known Bots: Disable
3. To save the profile, click **Create**.

**What to do next**

If you are ready to apply your new profile to endpoints, you do this by adding it to a policy rule. If you still need to define other profiles, you can do this later. During policy rule creation or editing, you select the endpoints to which to assign the policy. There are different ways of doing this, such as:

**Create a policy rule from the Prevention Profiles page**

1. Navigate to **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Profiles**.
2. Right-click your new profile, and select **Create a new policy rule using this profile**.
3. Configure the policy rule.

**Edit an existing policy rule from the Policy Rules page**

1. Navigate to **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Policy Rules**.
2. Right click an existing policy and select **Edit**.
3. Add your new profile to the policy rule.

**Create a new policy rule from the Policy Rules page**

1. Navigate to **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Policy Rules**.
2. Click **Add Policy**.
3. Configure a new policy that includes your new profile.

**Apply Web and API Security profiles to workloads**

> **Note:** ### Note
>
> **Note:** Web and API Security profiles and policies are currently a Beta feature.

Cortex XDR provides out-of-the-box protection for all registered workloads with a default security policy. To customize your security policy, create or edit one or more security profiles, and then attach the profiles to one or more policies.

Each policy you create must apply to one or more workload or workload groups. The **Prevention Policy Rules** table lists all the policy rules per operating system. Rules associated with one or more targets that are beyond your defined user scope are locked and cannot be edited.

1.  From Cortex XDR, create a policy rule.

    Do one of the following:

    *   Select **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Policy Rules**, and select **+ New Policy** or **Import from File**.

        > **Note:**
> NoteWhen importing a policy, select whether to enable the associated policy targets. Rules within the imported policy are managed as follows:
> - New rules are added to the top of the list.
> - Default rules override the default rule in the target tenant.
> - Rules without a defined target are disabled until the target is specified.

    * Select **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Profiles**, right-click the profile that you want to assign, and click **Create a new policy rule using this profile**.
2. Enter a policy name, and a description (optional) that describes the purpose or intent of the policy.
3. Select the **Platform** for which you want to create a new policy.
4.  Select the desired profiles that you want to apply in this policy.

    If you do not specify a profile, the default profiles are used.
5. Click **Next**.
6.  Use the filters to assign the policy to one or more workloads or workload groups.

    Cortex XDR automatically applies the platform filter you selected and, if it exists, the **Group Name** according to the groups within your defined user scope.
7. Click **Done**.
8.  In the **Policy Rules** table, change the rule position, if needed, to order the policy relative to other policies.

    The Cortex XDR agent evaluates policies from top to bottom. When the Cortex XDR agent finds the first match, it applies that policy as the active policy. To move the rule, select the arrows and drag the policy to the desired location in the policy hierarchy.

    Right-click to display and use one of the following options **View Policy Details**, **Edit**, **Save as New**, **Disable**, and **Delete**.
9.  If you want to export policies, select one or more policies, right-click, and select **Export Policies**. You can include the associated **Policy Targets**, **Global Exceptions**, and workload groups.

    > **Note:**
> NoteThe exported file is encoded in Base64 and cannot be edited.

**Manage Web and API Security prevention profiles**

After you create and customize your Web and API Security prevention profiles, you can manage them from the **Prevention Profiles** page as needed.

**View the prevention policy rules that use a specific prevention profile**

Before you modify or delete a profile, you can check which policy rules, if any, use the profile.

*   From **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Profiles**, right-click the profile and select **View policy Rules**.

    Cortex XDR opens the **Prevention Policy Rules** page on a new tab. This page is filtered, and only displays the rules that use the profile that you selected.

**Edit, export, duplicate, or delete a prevention profile**

Edit a profile:

1. From **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Profiles**, right-click the profile and select **Edit**.
2. Make your changes, and then click **Save**.

Export a profile:

1. From **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Profiles**, right-click the profile and select **Export Profile**.
2. Click **Export**. The profile is downloaded to your computer.

Duplicate a profile:

1. From **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Profiles**, right-click the prevention profile and select **Save as New**. A new profile is displayed, containing the values from the profile that you selected.
2. Edit the profile name and description, edit any values that you want to change, and then click **Create**.
3. Populate a new prevention policy rule with your new profile.

Delete a profile:

1. If necessary, delete or detach any policy rules that use the profile before attempting to delete it.
2. From **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Profiles**, locate the profile that you want to remove. The profile's **Usage Count** cell must have a 0 (zero) value.
3. Right-click the prevention profile and select **Delete**.
4. To confirm the deletion, click **Yes**.

**Populate a new prevention policy rule with a prevention profile**

1.  From **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Profiles**, right-click the profile and select **Create a new policy rule using this profile**.

    Cortex XDR automatically populates the **Platform** selection based on your profile configuration, and assigns the profile based on the profile type.
2. For **Policy Name**, enter a meaningful name, and optionally, add a description for the policy rule.
3. Assign any additional profiles that you want to apply to your policy rule, and click **Next**.
4. Select the target workloads for the policy rule, or use the filters to define criteria for the policy rule to apply, and then click **Next**.
5. Review the policy rule summary, and then click **Done**.

**View information about your Web and API Security prevention profiles**

The following table displays the fields that are available on the **Prevention Profiles** page, in alphabetical order. The table includes both default fields and additional fields that are available in the column manager. To view this page, go to **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Profiles**.

| Field | Description |
| --- | --- |
| Associated Targets | The endpoints or endpoint groups to which the profile is assigned |
| Created By | The administrator who created the prevention profile |
| Created Time | The date and time at which the prevention profile was created |
| Description | An optional description entered by an administrator to describe the prevention profile |
| Modification Time | The date and time at which the prevention profile was modified |
| Modified By | The administrator who modified the prevention profile |
| Name | The prevention profile name |
| Profile ID | The ID assigned to to the profile by Cortex XDR |
| Summary | Summary of prevention profile configuration |
| Type | The prevention profile type |
| Usage Count | The number of policy rules that use the profile. If you want to delete a profile, ensure that this cell displays "0". |

**Add a disable prevention rule for cloud workloads**

You can create granular exceptions to prevention actions defined for your workloads. These exception rules may be useful when you have processes that are essential to your organization, and must not be terminated. To cover all your workloads, you can configure different exception rules per platform. Cortex XDR still generates issues from the disabled rules.

> **Note:** ### Important
>
> **Note:** * All applicable prevention actions are skipped for the files and process that match the properties defined in the rule.
> * Consider the consequences of disabling a prevention rule before you add the exception, and monitor it over time.

1. Go to **Settings** → **Exceptions Configuration** → **Disable Prevention Rules**.
2. Click **Add Rule**, and select **Web and API Security**.
3. For **Rule Name**, enter a meaningful name for the rule.
4. (Optional) Enter a description for the business reason or intent for the rule.
5. Click **Next**.
6. For **Exception Effect**, choose an option:
   * **Disable prevention and report**: Disable the prevention modules included in this rule and report on it.
   * **Disable prevention and do not report**: Disable the prevention modules included in this rule but do not report on it.
7. For **Platform**, select the operating system that you require.
8.  Under **Target Properties**, you can configure any combination of parameters. If a parameter is not specified, all values are allowed. You can use wildcards for matching. Press Enter to add the target properties. Repeat this step for additional target properties.

    When you specify two or more values, the exception is applied only if the file satisfies all the specified target properties.

    * **Domain**: Specify a domain.
    * **IP**: Specify an IP address.
    *   **User Agent**: Specify the application's User-Agent ID that is used in the headers of an API request.

        For example, if the user agent is `"User-Agent:paypal.com"`, enter `paypal.com` here.
    * **Path**: Specify the path to the required files or folders.
9.  For **Modules**, select one or more security modules that won't trigger prevention actions.

    The actions triggered by the other modules are not affected.
10. For **Scope**, select the scope for the rule:
    * If you want to apply the rule to all workloads, select **Global**.
    * If you want to apply the rule to only specific exception profiles, click **Exception Profiles**, and then select them from the list.
11. Click **Next**.
12. Review the configurations for the exception, and if the risks are acceptable to you, select **I understand the risk**, and then click **Create**.

**Add a support exception rule for cloud workloads**

You can define and manage exceptions based on files received from the customer support team. You can apply the rule across all of your workloads or to specific profiles.

1. From **Settings** → **Exceptions Configuration** → **Support Exception Rules**, click **+ Import from file**.
2. Locate the JSON file that you received from the customer support team, and either drag and drop the file to this dialog box, or click **Browse** to locate the file.
3. Select **Profile/s** to apply the rule to one or more specific profiles, or select **Global** to apply to all workloads.
   * If you want to apply the rule to existing profiles, select them from the list.
   * If you want to apply the rule to a new profile, click **New Profile**, and enter the name of the new profile.
4. Click **Import**.

**Add a legacy exception rule for cloud workloads**

