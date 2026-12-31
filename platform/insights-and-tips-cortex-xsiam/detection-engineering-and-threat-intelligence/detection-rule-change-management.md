# Detection rule change management
> Learn how to safely test, version, export, and audit detection rule changes in Cortex.
Applies to: XSIAM XDR
src: cortex-xsiam/insights-and-tips-cortex-xsiam/detection-engineering-and-threat-intelligence/detection-rule-change-management, cortex-xdr/insights-and-tips-cortex-xdr/detection-engineering-and-threat-intelligence/detection-rule-change-management

Use the following practices to manage changes to detection logic safely.

| Content | How changes are tracked |
|---|---|
| Rules, playbooks, and parsers delivered in Marketplace content packs | Versioned with the content pack. You can update or revert to a different pack version. |
| Custom BIOC and correlation rules | Changes are recorded in the management audit log. Before you make a significant edit, duplicate the rule or export it so you can restore the previous logic. |

### Recommended practice

[only XSIAM]

1. **Duplicate before editing.** Keep a disabled copy of the original rule until the new version is validated.
2. **Export rules.** Export correlation rules and keep them in your own source control.
3. **Test in a dataset.** Set a modified correlation rule to **Save data to a dataset** first, compare the results with the original, then switch it to raise issues.
4. **Review the audit log.** Use [Monitor administrative activity](../../onboard-cortex-xsiam/post-deployment/data-and-log-forwarding/forward-logs-and-data-from-cortex-xsiam-to-external-services/monitor-administrative-activity.md) to see who changed which rule, and when.

See [Create a correlation rule](../../detect-investigate-and-respond-to-threats/threat-management/detection-rules/what-are-detection-rules/whats-a-correlation-rule/create-a-correlation-rule.md) and [Create a BIOC rule](../../detect-investigate-and-respond-to-threats/threat-management/detection-rules/what-are-detection-rules/whats-a-bioc/create-a-bioc-rule.md).

[/only]

[only XDR]

1. **Duplicate before editing.** Keep a disabled copy of the original rule until the new version is validated.
2. **Export rules.** Export correlation rules and keep them in your own source control.
3. **Test in a dataset.** Set a modified correlation rule to **Save data to a dataset** first, compare the results with the original, then switch it to raise issues.
4. **Review the audit log.** Use Monitor administrative activity to see who changed which rule, and when.

See Create a correlation rule and Create a BIOC rule.

[/only]
