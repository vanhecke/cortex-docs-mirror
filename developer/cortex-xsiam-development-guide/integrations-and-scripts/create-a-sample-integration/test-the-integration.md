---
description: Cortex XSIAM steps for testing a sample integration.
tags:
  - cortex-xsiam
---

# Test the integration

1. Go to **Settings** → **Data Sources & Integrations** and click **Add New**.
2.  Search for Yoda. Click **Add**.

    You do not have to enter an API key unless you have the paid version.
3. To test connectivity, click the **Test** button.&#x20;
4. If the connection is successful, you will see Success and the date/time displayed.
5.  Click **Connect**.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p><strong>Note</strong></p><p>If you have an integration open in two different tabs, you may encounter an error where your changes aren’t saved. In this case, take a screenshot of your changes, close both tabs, and then reopen one tab. Enter your changes again and save.</p></div>
6.  Go to the Playground and type:\
    `!yoda-speak-translate` together with any English string for the argument, for example "_Hello, my name is John Smith. We are learning about integrations._"

    In the War Room, you should see the table created with the `tableToMarkdown` function and results.
7.  View the integration output in the context.

    In this example, `YodaSpeak` is the root for `The Force`. If the translation changes the next time we run the command, the translation field will be updated.

### Add the sample integration to a playbook

You can see the power of integrations when you include them in a playbook. Create a playbook that translates the `Details` field in an issue into Yoda Speak and then prints it to the War Room.

1. Go to **Playbooks** and click **Build** **New Playbook**.
2. Name the playbook _Yoda Speak_.
3. In the task library, in the Blank Task section, drag and drop the task into the playbook.
   1. In the Script field, add the **yoda-speak-translate (Yoda Speak)** scrip&#x74;**.**
   2. To pull the text string from the issue `Details`, in the Inputs tab of the task, click the curly brackets, then **ISSUE DETAILS** > **Details**.
   3. Click **Close** and then **Save**.
4. Add a print task.&#x20;
   1. Drag and drop the blank task into the playbook.
   2. Name the task "print".
   3. In the Script field, add the **Print** script.
   4. Under Inputs, to pull the text from the issue, click the curly brackets.
   5. Under `yoda-speak-translate`, choose **Translation** and click **Close** and then **Save**.
5. Connect the tasks in the playbook. Use your cursor to create lines between **Playbook Start** and **yoda-speak-translate** and between **yoda-speak-translate** and **print**.
6. Save the playbook.
7. Test the playbook.&#x20;
8.  Click **Edit**, then click **Debugger Panel** and then click **New Mock Issue**. Select an alert with a **Description** field. Click **Run**.

    Check the **Context** in the Debugger Panel for the YodaSpeak output. See [Debugging](../../testing/debugging) for more details.

{% hint style="info" %}
Real-world integrations are usually more complex. Like any code, integrations require maintenance and can be extended over time, for example, with new features and commands.
{% endhint %}

To ensure integrations perform as expected, content packs can have [unit tests](../../testing/unit-testing), as well as [test playbooks](../../testing/test-playbooks). Learn more about [contributing content](../../contributing-content).
