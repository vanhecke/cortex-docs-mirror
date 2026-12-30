# Access to playbooks

Path: Cortex Cloud Posture Management > Cases and issues > Investigation and response > Automation > Playbooks > Access to playbooks
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/playbooks/access-to-playbooks
Products: cortex-cloud-posture, cortex-cloud
Summary: Control access to playbooks and their content.
Access to playbooks is managed at the object level, enforcing least-privileged access for automation logic. This ensures that sensitive workflows, such as remediation playbooks or custom playbooks, are only visible to and editable by authorized users. For a complete description of how object-level access affects playbook visibility, see Manage access to playbooks and scripts.

**Playbook access roles**

When a playbook is shared, users are assigned one of the following levels:

* **Owner**: Full control over the object and its permissions.
* **Editor**: Can view and modify the playbook definition and logic.
* **Viewer**: Can view the playbook structure and use it in workflows but cannot make changes.
