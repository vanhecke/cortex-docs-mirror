---
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Set an alias for an endpoint

### Configure an alias to identify one or more endpoints by a name that is different from the endpoint hostname.

To identify one or more endpoints by a name that is different from the endpoint hostname, you can configure an alias. You can set an alias for a single endpoint or set an alias for multiple endpoints in bulk. To quickly search for the endpoints during an investigation and when you need to take action, you can use either the endpoint hostname or the alias.

{% stepper %}
{% step %}
Select Inventory → Endpoints → All Endpoints.
{% endstep %}

{% step %}
Select one or more endpoints.
{% endstep %}

{% step %}
Right-click anywhere in the endpoint rows.
{% endstep %}

{% step %}
Select Endpoint Control → Change Endpoint Alias.
{% endstep %}

{% step %}
Enter the alias name and click Update.

{% hint style="info" %}
**Tip:**

If you change your mind in the future, you can select Endpoint Control → Change Endpoint Alias again, and delete the required aliases.
{% endhint %}
{% endstep %}

{% step %}
Use the Quick Launcher to search the endpoints by alias across Cortex XDR.
{% endstep %}
{% endstepper %}
