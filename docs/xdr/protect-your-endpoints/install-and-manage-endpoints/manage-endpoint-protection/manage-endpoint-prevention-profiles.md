# Manage endpoint prevention profiles

Path: Cortex XDR Documentation > Protect your endpoints > Install and manage endpoints > Manage endpoint protection > Manage endpoint prevention profiles
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/protect-your-endpoints/install-and-manage-endpoints/manage-endpoint-protection/manage-endpoint-prevention-profiles
Products: cortex-xdr
You can manage the endpoint prevention profiles of your Cortex XDR agent endpoints in various ways, including editing, duplicating, and populating endpoint prevention policy rules.

After you create and customize your endpoint prevention profiles, you can manage them from the Prevention Profiles page as needed.

### View the prevention policy rules that use a specific prevention profile

Before you modify or delete a profile, you can check which policy rules, if any, use the profile.

From `Inventory` → `Endpoints` → `Policy Management` → `Prevention` → `Profiles`, right-click the profile and select `View policy Rules`.

> **Note:** Cortex XDR opens the `Prevention Policy Rules` page on a new tab. This page is filtered, and only displays the rules that use the profile that you selected.

### Edit, export, duplicate, or delete an endpoint prevention profile

#### Edit a profile:

Step 1

From `Inventory` → `Endpoints` → `Policy Management` → `Prevention` → `Profiles`, right-click the profile and select `Edit`.

Step 2

Make your changes, and then click `Save`.

#### Export a profile:

Step 3

From `Inventory` → `Endpoints` → `Policy Management` → `Prevention` → `Profiles`, right-click the profile and select `Export Profile`.

Step 4

Click `Export`. The profile is downloaded to your computer.

#### Duplicate a profile:

Step 5

From `Inventory` → `Endpoints` → `Policy Management` → `Prevention` → `Profiles`, right-click the prevention profile and select `Save as New`. A new profile is displayed, containing the values from the profile that you selected.

Step 6

Edit the profile name and description, edit any values that you want to change, and then click `Create`.

Step 7

Populate a new prevention policy rule with your new profile.

#### Delete a profile:

Step 8

If necessary, delete or detach any policy rules that use the profile before attempting to delete it.

Step 9

From `Inventory` → `Endpoints` → `Policy Management` → `Prevention` → `Profiles`, locate the profile that you want to remove. The profile's `Usage Count` cell must have a `0 (zero)` value.

Step 10

Right-click the prevention profile and select `Delete`.

Step 11

To confirm the deletion, click `Yes`.

### Populate a new prevention policy rule with a prevention profile

Step 12

From `Inventory` → `Endpoints` → `Policy Management` → `Prevention` → `Profiles`, right-click the profile and select `Create a new policy rule using this profile`.

> **Note:** Cortex XDR automatically populates the `Platform` selection based on your profile configuration, and assigns the profile based on the profile type.

Step 13

For `Policy Name`, enter a meaningful name, and optionally, add a description for the policy rule.

Step 14

Assign any additional profiles that you want to apply to your policy rule, and click `Next`. A list of endpoints is displayed.

Step 15

Select the target endpoints for the policy rule, or use the filters to define criteria for the policy rule to apply, and then click `Next`.

Step 16

Review the policy rule summary, and then click `Done`.
