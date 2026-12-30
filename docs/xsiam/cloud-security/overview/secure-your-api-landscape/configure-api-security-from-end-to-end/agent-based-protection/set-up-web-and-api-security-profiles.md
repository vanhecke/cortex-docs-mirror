# Set up Web and API Security profiles

Path: Cortex XSIAM Documentation > Cloud Security > Web and API Security (WAAS) > Secure your API landscape > Configure API security from end to end > Agent-based protection > Set up Web and API Security profiles
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/cloud-security/overview/secure-your-api-landscape/configure-api-security-from-end-to-end/agent-based-protection/set-up-web-and-api-security-profiles
Products: cortex-xsiam
Summary: Configure Cortex XSIAM Web and API Security profiles to detect, report, or block threats on Linux workloads.
> **Note:** ### Note
>
> **Note:** Web and API Security profiles and policies are currently a Beta feature.

You can configure Web and API Security profiles to provide comprehensive real-time detection and protection for web-based applications and APIs running on Linux-based workloads. These profiles can be applied to policies for such workloads.

For each setting that you want to override, clear the corresponding option to **Use Default**, and then select the setting of your choice.

> **Note:** ### Note
>
> **Note:** In this profile, the **Report** options configure the workload to report the corresponding malicious applications or APIs to Cortex XSIAM, without blocking them. The **Disabled** options configure the workloads to neither analyze nor report the corresponding malware or behavior.

1. Add a new profile and define basic settings.
   1. From Cortex XSIAM, select **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Profiles**. Click **+Add Profile**, and select whether to create a new profile, or to import a profile from a file.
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

What to do next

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
