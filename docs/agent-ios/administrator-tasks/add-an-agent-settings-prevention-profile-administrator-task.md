# Add an Agent Settings Prevention Profile (Administrator Task)

Path: Cortex XDR Agent iOS Guide > Administrator Tasks > Add an Agent Settings Prevention Profile (Administrator Task)
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr-agent-ios-guide/9.4/administrator-tasks/add-an-agent-settings-prevention-profile-administrator-task
Products: cortex-xdr-agent-ios-9-4, cortex-xdr-agent
Summary: You can use Agent Settings prevention profiles to customize Cortex XDR agent settings for different platforms and groups of users.
You can use Agent Settings prevention profiles to customize the Cortex XDR agent settings for different platforms and groups of users. Configure an Agent Settings profile on the Cortex XDR or XSIAM tenant.

1. Add a new profile and define basic settings.
   1.  Select **Endpoints** → **Policy Management** → **Prevention** → **Profiles**. Click **+Add Profile**, and select whether to create a new profile or import a profile from a file.

       > **Note:**
> NoteNew profiles based on imported profiles are added, and do not replace existing ones.

   2. Select the **iOS** platform, and **Agent Settings** as the profile type.
   3. Click **Next**.
   4. For **Profile Name**, enter a unique name for the profile. The name can contain only letters, numbers, or spaces, and must be no more than 30 characters. The name will be visible from the list of profiles when you configure a policy rule.
   5. For **Description**, to provide additional context for the purpose or business reason for creating the profile, enter a profile description. For example, you might include an incident identification number or a link to a help desk ticket.
2.  Configure the following notifications that can be pushed to the iOS device.

- App Notifications: Enabled
- App Notifications: Disabled
- Jailbreak Detection: Enabled
- Jailbreak Detection: Disabled
- Restart Recommendation: Enabled
- Restart Recommendation: Disabled
- Stationary Device Indicators: Enabled
- Stationary Device Indicators: Disabled
3. To save the profile, click **Create**.

**Assign the profile to a prevention policy rule**

1. Select Endpoints → Policy Management → Prevention → Policy Rules.
2.  Do one of the following:

    * To create a new policy or import a policy, click **+Add Policy** and select whether to **Create New** or **Import from File**. Enter a meaningful **Policy Name** and **Description**.
    * Edit an existing policy rule.

    > **Note:**
> NoteNew imported policies are added, not replaced.

3. For **Platform**, select **iOS**, and then for **Agent Settings**, select the profile that you created.
4. Click **Next**.
5. Select the iOS devices to which you want to assign the policy.
6. Click **Done**.
