# Manage endpoint prevention profiles

Path: Cortex XSIAM Documentation > Protect your endpoints > Endpoint security > Install and manage endpoints > Manage endpoint protection > Manage endpoint prevention profiles
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/protect-your-endpoints/endpoint-security/install-and-manage-endpoints/manage-endpoint-protection/manage-endpoint-prevention-profiles
Products: cortex-xsiam
Summary: Manage Cortex XSIAM endpoint prevention profiles and their applied protection settings.
You can manage the endpoint prevention profiles of your Cortex XDR agent endpoints in various ways, including editing, duplicating, and populating endpoint prevention policy rules.

After you create and customize your endpoint prevention profiles, you can manage them from the Prevention Profiles page as needed.

### View the prevention policy rules that use a specific prevention profile

Before you modify or delete a profile, you can check which policy rules, if any, use the profile.

* From **Inventory → Endpoints → Policy Management → Prevention → Profiles**, right-click the profile and select **View policy Rules**.

Cortex XSIAM opens the Prevention Policy Rules page on a new tab. This page is filtered, and only displays the rules that use the profile that you selected.

### Edit, export, duplicate, or delete an endpoint prevention profile

#### Edit a profile:

Step 1

From **Inventory → Endpoints → Policy Management → Prevention → Profiles**, right-click the profile and select **Edit**.

Step 2

Make your changes, and then click **Save**.

#### Export a profile:

Step 3

From **Inventory → Endpoints → Policy Management → Prevention → Profiles**, right-click the profile and select **Export Profile**.

Step 4

Click **Export**. The profile is downloaded to your computer.

#### Duplicate a profile:

Step 5

From **Inventory → Endpoints → Policy Management → Prevention → Profiles**, right-click the prevention profile and select **Save as New**. A new profile is displayed, containing the values from the profile that you selected.

Step 6

Edit the profile name and description, edit any values that you want to change, and then click **Create**.

Step 7

Populate a new prevention policy rule with your new profile.

#### Delete a profile:

> **Warning:** If necessary, delete or detach any policy rules that use the profile before attempting to delete it.

Step 8

From **Inventory → Endpoints → Policy Management → Prevention → Profiles**, locate the profile that you want to remove. The profile's **Usage Count** cell must have a 0 (zero) value.

Step 9

Right-click the prevention profile and select **Delete**.

Step 10

To confirm the deletion, click **Yes**.

### Populate a new prevention policy rule with a prevention profile

Step 11

From **Inventory → Endpoints → Policy Management → Prevention → Profiles**, right-click the profile and select **Create a new policy rule using this profile**.

Cortex XSIAM automatically populates the Platform selection based on your profile configuration, and assigns the profile based on the profile type.

Step 12

For Policy Name, enter a meaningful name, and optionally, add a description for the policy rule.

Step 13

Assign any additional profiles that you want to apply to your policy rule, and click **Next**. A list of endpoints is displayed.

Step 14

Select the target endpoints for the policy rule, or use the filters to define criteria for the policy rule to apply, and then click **Next**.

Step 15

Review the policy rule summary, and then click **Done**.
