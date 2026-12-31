# Inventory - Agent permissions
> Configure permissions for Endpoints (XDR Agent) in Cortex.
Applies to: XSIAM XDR
src: cortex-xsiam/reference-and-developer-docs/role-based-access-control/inventory-agent-permissions, cortex-xdr/reference-and-developer-docs/role-based-access-control/inventory-agent-permissions

This section controls access to endpoint agent management, security policies, host firewalls, device controls, and agent lifecycles.

[only XSIAM]

* [agent-administrations](inventory-agent-permissions/agent-administrations.md)
* [agent-groups](inventory-agent-permissions/agent-groups.md)
* [agent-prevention-policies](inventory-agent-permissions/agent-prevention-policies.md)
* [global-exceptions](inventory-agent-permissions/global-exceptions.md)
* [agent-profiles](inventory-agent-permissions/agent-profiles.md)
* [agent-extension-policies](inventory-agent-permissions/agent-extension-policies.md)
* [agent-installations](inventory-agent-permissions/agent-installations.md)
* [host-firewall](inventory-agent-permissions/host-firewall.md)
* [device-control](inventory-agent-permissions/device-control.md)

[/only]

**Warning:**
### Caution

* The Master switch: Setting **Agent Administrations** to View/Edit acts as a master switch that unlocks highly granular execution checkboxes (such as Agent Management, Pause Protection, and Agent Scan). Leaving these unchecked allows the user to view the administration without the ability to execute the actions.
* High-Risk Operations:
  * Pause Protection temporarily disables malware and exploit prevention, leaving endpoints actively vulnerable to threats.
  * Token Revocation permanently disconnects agents until they are manually re-enrolled.
  * Global Exceptions bypass prevention policies and can create severe security blind spots; implement strict change management workflows
