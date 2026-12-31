# Manage endpoint prevention profiles
Applies to: CLOUD-RT
Other versions: XDR `../../../protect-your-endpoints/install-and-manage-endpoints/manage-endpoint-protection/manage-endpoint-prevention-profiles.md`; XSIAM `../../../protect-your-endpoints/endpoint-security/install-and-manage-endpoints/manage-endpoint-protection/manage-endpoint-prevention-profiles.md`
src: cortex-cloud-runtime-security/endpoint-security/install-and-manage-endpoints/manage-endpoint-protection/manage-endpoint-prevention-profiles

Manage endpoint prevention profiles by viewing their policy usage, editing their settings, or creating policy rules.

Go to **Inventory** → **Endpoints** → **Policy Management** → **Prevention** → **Profiles**.

### Check profile usage

Check which policy rules use a profile before you modify or delete it.

Right-click the profile, then select **View Policy Rules**.

Cortex Cloud opens a filtered **Prevention Policy Rules** tab. It shows only rules using that profile.

### Manage a profile

#### Edit

1. Right-click the profile, then select **Edit**.
2. Make your changes, then click **Save**.

#### Export

1. Right-click the profile, then select **Export Profile**.
2. Click **Export** to download the profile.

#### Duplicate

1. Right-click the profile, then select **Save as New**.
2. Edit the name, description, and any settings.
3. Click **Create**.

Create a policy rule with the new profile.

#### Delete

**Warning:**
You can delete a profile only when its **Usage Count** is `0`.

1. Delete or detach every policy rule that uses the profile.
2. Locate the profile and confirm its **Usage Count** is `0`.
3. Right-click the profile, then select **Delete**.
4. Click **Yes** to confirm.

### Create a policy rule from a profile

Right-click the profile, then select **Create a new policy rule using this profile**.

Cortex Cloud sets the platform from the profile configuration. It also assigns the profile by type.

Enter a **Policy Name**. Optionally, add a description.

Assign additional profiles, then click **Next**. The endpoint list opens.

Select target endpoints. Alternatively, use filters to define the policy criteria. Click **Next**.

Review the policy rule summary, then click **Done**.
