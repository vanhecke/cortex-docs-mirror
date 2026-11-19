---
description: Register actions for use with Cortex XSIAM Agentic Assistant agents.
tags:
  - cortex-xsiam
---

# Register actions

You can register scripts, commands, and AI prompts as actions in the **Agentic Assistant Hub**. After a script, command, or AI prompt is registered as an action, it can be added to one or more agents. The agents can then execute the action as part of plans.

{% hint style="info" %}
To register actions, ensure you have the correct permissions. For more information, see [Agentic Assistant role-based access control](../agentic-assistant-role-based-access-control).
{% endhint %}

When you register an action, you provide a description, goal, and, optionally, a few-shot examples. This information helps agents understand how the action should be used.

When registering or editing an action, you can choose which specific inputs and outputs are visible to the LLM. For example, a script might have two inputs and five outputs, but for this action, only one input and two outputs are required, and only those are included in the action. This helps to create more focused actions and reduces unnecessary complexity.

{% hint style="info" %}
A single content item can be registered as different actions, with each action using different inputs and outputs from the same script. Only register the same script, command, or AI prompt as a new action if it is required for your use case, as providing an agent with many actions with overlapping abilities can reduce the ability of the agent to choose the most appropriate action.

While you can create multiple actions from a single content item, each action must have a different name.
{% endhint %}

If you try to register a script, command, or AI prompt that is already registered, you are presented with a list of the actions already using it, and you can review and decide if any of them are relevant for your current use case. If not, you can register the script, command, or AI prompt again as a different action.

How to register an action

{% stepper %}
{% step %}
Do one of the following:

* Click the **Agentic Assistant** icon in the upper right hand corner and expand the side panel ![expandmenuicon.png](https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-cc266222a596087d06dbfe1b25b52ee2a5531f2a%2F8831cde7fbca80ad67ac9b3c66b235a05414231896644e75d9c710d05741d244.png?alt=media\&token=cd4020fb-da82-4af6-a8a0-7b30bd67474d) to access the **Agentic Assistant Hub** menu item. From the **Actions** tab of the **Agentic Assistant Hub**, click **Register new action**.
* Within the script creation or editing screen, click <img src="https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-17030633e32a476cfe3a91a3e4c5e848671aa37f%2F860e6eb54bd3ae665125051cdb957ddbd3d9c026f75c4b54acce3f0d35f08d04.png?alt=media" alt="three-dots.png" data-size="line"> when viewing or editing a script and select **Register as action**.
* Within the **AI Prompts** library, select a prompt and click the more options icon to **Register as action**.
{% endstep %}

{% step %}
If you clicked **Register as action** from the **Scripts** or **AI Prompts** page, the name is prepopulated in the **Content chosen** field. If you clicked **Register action** from the **Agentic Assistant Hub**, select script, command, or AI prompt for the **Type of content** and select the content you want to register.
{% endstep %}

{% step %}
Enter an action **Name**, a short description of what the action does. Example: `Extract email`.
{% endstep %}

{% step %}
Describe the **Goal** of the action.
{% endstep %}

{% step %}
(Optional) By default, **Mark action as sensitive to require user approval** is selected, and the agent prompts the user to approve before executing the action. If you do not want the action marked as sensitive, clear the checkbox.
{% endstep %}

{% step %}
(Optional) Provide **Few-shot examples** to help the agent understand the context and the appropriate situations to invoke a specific action.
{% endstep %}

{% step %}
Click **Next**.
{% endstep %}

{% step %}
Choose your **Action Parameters**:

{% hint style="info" %}
Mandatory arguments cannot be deselected.
{% endhint %}

1. Choose which arguments and inputs to include in the action. If a content item contains descriptions of the inputs, the descriptions are prepopulated. If not, you can provide short descriptions. The descriptions help the agent understand the purpose of each input.
2. (Optional) Enter a default value for each input. The default value is used when the user does not specify the input.
3. Choose which script outputs to include in the action. If the content item contains descriptions of the outputs, the descriptions are prepopulated. If not, you can provide short descriptions. The descriptions help the agent understand the purpose of each output.
{% endstep %}

{% step %}
**Save changes**.

{% hint style="info" %}
The execution of system or custom actions that are based on integration commands can be restricted using [integration permissions](../../../reference-and-developer-docs/role-based-access-control/configuration-permissions/integrations-permissions).
{% endhint %}
{% endstep %}
{% endstepper %}
