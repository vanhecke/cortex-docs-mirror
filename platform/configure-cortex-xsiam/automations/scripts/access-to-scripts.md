# Access to scripts
> Control access to Cortex scripts using roles and permissions.
Applies to: XSIAM CLOUD-PM
Other versions: AGENTIX `../../../configure-cortex-agentix/automations/scripts/access-to-scripts.md`
src: cortex-xsiam/configure-cortex-xsiam/automations/scripts/access-to-scripts, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/scripts/access-to-scripts

Access to scripts is managed at the object level, ensuring that custom automation code and sensitive logic are restricted to authorized users. For a complete description of how object-level access affects script visibility and execution across Cortex, see [Manage access to playbooks and scripts](../../../onboard-cortex-xsiam/post-deployment/manage-user-roles-and-access-management/manage-access-to-objects/manage-access-to-playbooks-and-scripts.md).

### **Script access roles**

When a script is shared, users are assigned one of the following levels:

* **Owner**: Full control over the script and its permissions.
* **Editor**: Can view and modify the script code and settings.
* **Viewer**: Can view the code and use the script in playbooks or the CLI but cannot make changes.
