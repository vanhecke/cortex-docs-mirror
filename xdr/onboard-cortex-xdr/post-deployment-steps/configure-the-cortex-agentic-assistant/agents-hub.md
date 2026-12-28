---
description: Manage Cortex Agentic Assistant agents, actions, and integrations.
tags:
  - cortex-xdr
---

# Agents Hub

In Cortex XDR, you can interact with agents in the Agentic Assistant chat to automate case and issue investigation and response. Agents create and execute plans, which are sequences of actions (such as playbooks, scripts, and commands) designed to fulfill your requests.

Actions and agents are managed in the **Agents Hub**. To open the Agents Hub, click on the agent chat icon ![agent-chat-icon.png](https://2127116976-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FcyIgISZgANJYkmLlnwdK%2Fuploads%2Fgit-blob-dc8fd8c3903bfc27ee18031b997c44ff68858ff5%2Fagent-chat-icon.png?alt=media) in the upper right hand corner, click the side panel icon ![expandmenuicon.png](https://2127116976-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FcyIgISZgANJYkmLlnwdK%2Fuploads%2Fgit-blob-cc266222a596087d06dbfe1b25b52ee2a5531f2a%2F8831cde7fbca80ad67ac9b3c66b235a05414231896644e75d9c710d05741d244.png?alt=media\&token=45c9c2b2-0a87-4fa1-bbb4-5da4d3f60d50) to expand the menu if needed, and then click the **Agents Hub** menu item.

![](https://2127116976-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FcyIgISZgANJYkmLlnwdK%2Fuploads%2Fgit-blob-1a96c8a0afbf5c5862b56d5b8636e6617a984135%2Fe8104d7b88a34816f53f284152331f74d7091b80401177a430025e13bfaa7b1f.png?alt=media\&token=06c249a3-faf1-46f2-8285-f01cc5fa038e)

{% hint style="info" %}
### Note

To manage agents in the Agents Hub, you must have the proper permissions. For more information, see [Agentic Assistant role-based access control](agentic-assistant-role-based-access-control).
{% endhint %}

![](https://2127116976-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FcyIgISZgANJYkmLlnwdK%2Fuploads%2Fgit-blob-c1d6a2a13f074de2854ce4137eb97e49eeb90d82%2Fb70c1e7eddd0795340a1bd47d8f42bad737f49d077ea582abb5c674e51e8fac9.png?alt=media\&token=5bcfe678-032d-4abe-9d82-318d420eb345)

The **Agents Hub** includes the following components:

*   **Actions**

    Actions wrap diverse content items (such as playbooks, scripts, AI prompts, and commands) to make them accessible and executable by an agent. Cortex XDR provides system actions, and you can also create your own actions. Custom actions can be created from scripts, commands, and AI prompts.

    You can register new actions through the **Agents Hub** or from the **Scripts** or **AI Prompts** page. Actions can include functionality such as sending emails, extracting data, enriching information, or opening support cases. Multiple actions can be created from a single script, command, or AI prompt, if needed. An action can be added to multiple agents.
*   **Agents**

    An agent is a virtual persona that creates and executes domain-specific plans, at your request, to assist in your day-to-day SOC operations. An agent has roles and permissions that provide guardrails. Each agent is assigned a collection of actions that it can use as part of plans.

    The agent chooses the most relevant actions to fulfill a user's request. Agents process user requests, create plans, and orchestrate actions based on the user's goals and permissions (RBAC and SBAC).

    Cortex XDR provides system agents, and you can also create custom agents. In the Agentic Assistant chat, you can select any system agent, any agent you created, or any public agent.

    Agents can only use actions that have been assigned to them, and execution is limited to the user's existing permissions.
* From the **Agents** tab of the **Agents Hub**, you can hover over any agent card to see the **View** option. Click **View** to see all the actions assigned to the agent and their status.

In the **Agents Hub**, you can do the following:

* Register scripts, commands, and AI prompts as custom actions. After a script, command, or AI prompt is registered as a custom action, it can be assigned to agents and used in plans. For more information, see [Manage actions](agents-hub/manage-actions).
* View system and edit custom actions.
* Build agents and assign actions to agents.
* Enable and disable system agents and provide specific instructions. System agents have access to system actions that are assigned to the agent.
* Start a chat with any agent, by clicking the more options icon on the agent card and clicking **Start chat**.
