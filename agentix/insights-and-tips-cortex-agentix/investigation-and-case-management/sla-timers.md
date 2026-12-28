---
description: >-
  Learn how Cortex AgentiX uses timer fields and playbooks to measure SLA phases
  and escalate breached timers.
tags:
  - cortex-agentix
---

# SLA timers

Timer fields measure elapsed time for a phase of your process, such as time to assign or time to contain. You control timers from playbook tasks, so you can measure SLAs for each playbook and each phase.

### Enable timer fields

Timer fields are disabled by default. Enable **Timer Field** in **Settings** → **Configurations** → **General** → **Server Settings** → **Issues**. See [Configure issue timer fields](../../configure-cortex-agentix/cases-and-issues-configuration/customize-issue-fields-and-layouts/issue-fields/create-custom-issue-fields/issue-timer-fields/configure-issue-timer-fields).

### Control timers from a playbook

Edit a task or section header, open the **Timers** tab, and select an action and a timer field:

* `Timer.start`: start the timer.
* `Timer.pause`: pause without resetting elapsed time.
* `Timer.stop`: stop the timer. To restart it, first run `resetTimer`.

One task can run several timer actions, for example stopping the assignment timer and starting the remediation timer. Timers stop when the issue closes. See [Configure a playbook to run timers](../../configure-cortex-agentix/cases-and-issues-configuration/customize-issue-fields-and-layouts/issue-fields/create-custom-issue-fields/issue-timer-fields/configure-a-playbook-to-run-timers).

### Escalate on SLA breach

A timer reaching its SLA doesn't trigger an action by itself. Attach a script tagged `SLA` to escalate, notify, or reassign when the SLA is breached.

{% hint style="info" %}
Ask the Cortex Agentic Assistant to show all issues with an overdue SLA.
{% endhint %}
