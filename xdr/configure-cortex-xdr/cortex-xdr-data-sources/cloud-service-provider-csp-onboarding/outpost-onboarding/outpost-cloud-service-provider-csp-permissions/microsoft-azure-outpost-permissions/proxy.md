---
description: >-
  Review the Microsoft Azure permissions that Cortex XDR uses for the proxy VM
  in an outpost, organized by role.
tags:
  - cortex-xdr
---

# Proxy permissions

Proxy permissions let Cortex XDR manage the public IP addresses of the proxy VM. Scanner VMs that need internet access connect through the proxy VM.

The following table lists the roles that the proxy uses:

| Role or policy                                                         | Description                                                                                                                                                                                             | Created           |
| ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------- |
| [Main outpost role ({resource-group-name}-cortex-role)](proxy/wo-role) | Lets Cortex XDR create, attach, and delete the public IP addresses of the proxy VM. Covers only the outpost's resource group and, if **Outpost networking** is set to **Custom**, your virtual network. | For every outpost |
