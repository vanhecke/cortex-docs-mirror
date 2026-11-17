---
description: Restart Cortex XDR agents from Cortex XSIAM for endpoint troubleshooting.
tags:
  - cortex-xsiam
---

# Restart agent

You can restart an agent from the Cortex XSIAM tenant.

{% hint style="info" %}
This action is hidden by default.
{% endhint %}

As soon as the action is confirmed, the restart command triggers a restart of the agent on the endpoint.

{% stepper %}
{% step %}
From Cortex XSIAM, navigate to **Inventory → Endpoints → All Endpoints**. Select the relevant endpoint to restart and right-click + Alt, select **Endpoint Control → Restart Agent**, and click **OK**.
{% endstep %}

{% step %}
Select **I agree**, and then click **OK** to confirm restarting the agent on all selected endpoints.
{% endstep %}
{% endstepper %}
