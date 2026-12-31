# Access to playbooks
> Control access to Cortex playbooks using roles and permissions.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT
Other versions: AGENTIX `../../../configure-cortex-agentix/automations/playbooks/access-to-playbooks.md`
src: cortex-xsiam/configure-cortex-xsiam/automations/playbooks/access-to-playbooks, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/playbooks/access-to-playbooks, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/playbooks/access-to-playbooks, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/playbooks/access-to-playbooks

[only XSIAM]

Access to playbooks is managed at the object level, enforcing least-privilege access for automation logic. This ensures that sensitive workflows, such as remediation playbooks or custom playbooks, are only visible to and editable by authorized users. For a complete description of how object-level access affects playbook visibility across Cortex XSIAM, see [Manage access to playbooks and scripts](../../../onboard-cortex-xsiam/post-deployment/manage-user-roles-and-access-management.md).

[/only]

[only XDR]

Access to playbooks is managed at the object level, enforcing least-privileged access for automation logic. This ensures that sensitive workflows, such as remediation playbooks or custom playbooks, are only visible to and editable by authorized users. For a complete description of how object-level access affects playbook visibility across Cortex XDR, see [Manage access to playbooks and scripts](../../../onboard-cortex-xsiam/post-deployment/manage-user-roles-and-access-management.md).

[/only]

[only CLOUD-PM]

Access to playbooks is managed at the object level, enforcing least-privileged access for automation logic. This ensures that sensitive workflows, such as remediation playbooks or custom playbooks, are only visible to and editable by authorized users. For a complete description of how object-level access affects playbook visibility, see Manage access to playbooks and scripts.

[/only]

[only CLOUD-RT]

Access to playbooks is managed at the object level, enforcing least-privileged access for automation logic. This ensures that sensitive workflows, such as remediation playbooks or custom playbooks, are only visible to and editable by authorized users. For a complete description of how object-level access affects playbook visibility, see [Manage access to playbooks and scripts](../../../onboard-cortex-xsiam/post-deployment/manage-user-roles-and-access-management/manage-access-to-objects/manage-access-to-playbooks-and-scripts.md).

[/only]

### **Playbook access roles**

When a playbook is shared, users are assigned one of the following levels:

* **Owner**: Full control over the object and its permissions.
* **Editor**: Can view and modify the playbook definition and logic.
* **Viewer**: Can view the playbook structure and use it in workflows but cannot make changes.
