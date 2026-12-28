---
tags:
  - cortex-xdr
---

# Remove an endpoint tag

Depending on where you created your tag, Server or Agent, you can choose to edit or remove the tags.

{% hint style="warning" %}
**Note:**

If you remove the tag and there are assigned users or user groups with scope settings, this can impact user permissions in the system.
{% endhint %}

### Remove an Endpoint tag from the Cortex XDR agent

{% stepper %}
{% step %}
Navigate to the `Cytool` folder location and open the `CLI` as an administrator.
{% endstep %}

{% step %}
**Cytool Argument:** `cytool endpoint_tags remove "tag1 [,tag2, ...,tagN]"`.
{% endstep %}
{% endstepper %}

### Remove an Endpoint tag from the Cortex XDR management console

{% stepper %}
{% step %}
Navigate to `Inventory` → `Endpoints` → `All Endpoints` → `Tags` field.
{% endstep %}

{% step %}
Select one or more endpoints, right-click, and select `Endpoint Control` → `Remove Endpoint Tags`.
{% endstep %}

{% step %}
Click `Save`.
{% endstep %}
{% endstepper %}
