# Issue context data
> View and use Cortex context data stored for an issue.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/automations/context-data/issue-context-data, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/context-data/issue-context-data, cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/context-data/issue-context-data, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/context-data/issue-context-data, cortex-agentix/configure-cortex-agentix/automations/context-data/issue-context-data

[only XSIAM AGENTIX]

When an issue is generated, context data is captured from the issue fields and from any automations, such as commands, playbooks, correlation rules, and scripts. Context data includes keys (strings) and values (numbers, maps, arrays, and strings).

[/only]

[only XSIAM]

To see context data for an issue, open the issue card and click the **Issue Context Data** icon[icon: issue context data icon].

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

To see context data for an issue, open the issue card and click the **Issue Context Data** icon [icon: issue context data icon].

[/only]

Consider the following information when working with context data:

[only XSIAM]

* When an issue is created, the issue field data is stored under the `issue` key in the context data. When an investigation is opened and commands are run, the data returned from those commands is stored outside of the main `issue` key.
* Issue context data is split into two tabs. The **Issue** tab contains the context data from the issue fields and the commands run on the issue. The **Case** tab contains the parent case fields and other case data. None of this data is added to the context data for the parent case unless you add it.
* You can add keys and values to the context data. This is useful when developing playbooks and other automations. For more information, see [Add context data to an issue](add-context-data-to-an-issue.md).
* When running automations on an issue, the issue can access context data from its parent case; however, it cannot access context data from other issues. If you want to use context data from other issues, add it to the parent case.

[/only]

[only XDR CLOUD-PM CLOUD-RT]

* When an issue is created, the issue field data is stored under the `issue` key in the context data. When an investigation is opened and commands are run, the data returned from those commands is stored outside of the main `issue` key.
* Issue context data is split into two tabs. The **Issue** tab contains the context data from the issue fields and the commands run on the issue. The **Case** tab contains the parent case fields and other case data. None of this data is added to the context data for the parent case unless you add it.
* You can add keys and values to the context data. This is useful when developing playbooks, and other automations. For more information, see [Add context data to an issue](add-context-data-to-an-issue.md).
* When running automations on an issue, the issue can access context data from its parent case; however, it cannot access context data from other issues. If you want to use context data from other issues, add it to the parent case.

[/only]

[only AGENTIX]

* When an issue is created, the issue field data is stored under the `issue` key in the context data. When an investigation is opened, and commands are run, the data returned from those commands is stored outside of the main `issue` key.
* Issue context data is split into two tabs. The **Issue** tab contains the context data from the issue fields and the commands run on the issue. The **Case** tab contains the parent case fields and other case data. None of this data is added to the context data for the parent case unless you add it.
* You can add keys and values to the context data. This is useful when developing playbooks, and other automations. For more information, see [Add context data to an issue](add-context-data-to-an-issue.md).
* When running automations on an issue, the issue can access context data from its parent case; however, it cannot access context data from other issues. If you want to use context data from other issues, add it to the parent case.

[/only]
