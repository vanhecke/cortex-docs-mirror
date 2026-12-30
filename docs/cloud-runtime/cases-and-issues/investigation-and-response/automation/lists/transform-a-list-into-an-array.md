# Transform a list into an array

Path: Cortex Cloud Runtime Security > Cases and issues > Investigation and response > Automation > Lists > Transform a list into an array
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/automation/lists/transform-a-list-into-an-array
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/cases-and-issues/investigation-and-response/automation/lists/transform-a-list-into-an-array
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/lists/transform-a-list-into-an-array
Applies to: Cortex Cloud, Cortex XDR
Products: cortex-cloud, cortex-cloud-runtime
Summary: Transform a list into an array for automation tasks.

Create a transformer to split a list into an array, add or edit a task in a playbook, or map an instance.

1. Go to Investigation & Response → Automation → Playbooks and create or edit a playbook.
2. Select Create Task.
3. In the Choose script field, select the Set automation.
4. In the Key field, enter the key name.
5. In the value field, click {}
6. Add a transformer.
   1. Click Filters And Transformers.
   2. In the Get field, click {}.
   3. Expand the Lists node and select a list to transform.
   4. In Apply transformers on the field, click Add transformer.
   5. Search for and select Split.
   6. (Optional) In the delimiter field, type the delimiter used to separate the items in the string (default is ",").
   7. Click Save.
7. Save the task and playbook.
