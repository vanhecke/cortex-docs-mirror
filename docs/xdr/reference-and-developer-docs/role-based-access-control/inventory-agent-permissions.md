# Inventory - Agent permissions

Path: Cortex XDR Documentation > Reference and developer docs > Role-Based Access Control > Inventory - Agent permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/reference-and-developer-docs/role-based-access-control/inventory-agent-permissions
Products: cortex-xdr
Summary: Configure permissions for Endpoints (XDR Agent).
This section controls access to endpoint agent management, security policies, host firewalls, device controls, and agent lifecycles.

> **Warning:** ### Caution
>
> **Warning:** * The Master switch: Setting **Agent Administrations** to View/Edit acts as a master switch that unlocks highly granular execution checkboxes (such as Agent Management, Pause Protection, and Agent Scan). Leaving these unchecked allows the user to view the administration without the ability to execute the actions.
> * High-Risk Operations:
> **Warning:** * Pause Protection temporarily disables malware and exploit prevention, leaving endpoints actively vulnerable to threats.
> * Token Revocation permanently disconnects agents until they are manually re-enrolled.
> **Warning:** * Global Exceptions bypass prevention policies and can create severe security blind spots; implement strict change management workflows
