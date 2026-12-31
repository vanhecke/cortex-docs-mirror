# Convert migrated custom rules to XQL
> Migrate your existing custom cloud security rules from Prisma to XQL.
Applies to: CLOUD-PM CLOUD-RT
src: cortex-cloud-posture-management/onboard-and-configure/deployment-steps-and-checklist/upgrade-from-prisma-cloud-to-cortex-cloud/convert-migrated-custom-rules-to-xql, cortex-cloud-runtime-security/onboard-and-configure/deployment-steps-and-checklist/upgrade-from-prisma-cloud-to-cortex-cloud/convert-migrated-custom-rules-to-xql

If you have migrated your existing custom cloud security rules using the actions in **Copy Content** prior to the October/November 2026 Cortex release, you can choose to automatically convert these rules from Cortex RQL to native Cortex XQL.

The converted rules inherit all metadata from your legacy rules and undergo syntactic validation. This conversion is supported for your currently active, linked Prisma Cloud tenant. Rules imported from previously linked or historical tenants are not supported.

**Note:**
This conversion applies exclusively to existing custom cloud security rules that were migrated using the **Copy Content** actions prior to the October/November 2026 Cortex release. Any rule modified within Cortex following the content copy step cannot be converted automatically through this action; manual conversion by Palo Alto Networks support is required for those rules.

[only CLOUD-PM]

1. Click the **Convert Now** button next to **Convert Migrated Custom Rules to XQL** to initiate the rule migration.
2. The UI displays a message confirming how many rules are about to be converted. Confirm that you would like to proceed with the conversion.
3. Once the conversion has completed, you can see how many rules have been successfully converted. Click on V**iew log** to see conversion status of each rule. For successfully converted rules, you will see the following status/reason: _Converted/Converted to XQL successfully_. If a rule has not been converted, the log describes the reason why it happened.
4. If needed, retry the process by clicking **Retry**. Upon selecting **Retry**, only the remaining unconverted rules are picked up for processing, rather than the entire initial set, so the number of retried rules may not match the number of rules that were initially processed.

[/only]

[only CLOUD-RT]

1. Click the **Convert Now** button next to **Convert Migrated Custom Rules to XQL** to initiate the rule migration.
2. The UI displays a message confirming how many rules are about to be converted. Confirm that you would like to proceed with the conversion.
3. Once the conversion has completed, you can see how many rules have been successfully converted. Click on V**iew log** to see conversion status of each rule. For successfully converted rules, you will see the following status/reason: _Converteed/Converted to XQL successfully_. If a rule has not been converted, the log describes the reason why it happened.
4. If needed, retry the process by clicking **Retry**. Upon selecting **Retry**, only the remaining unconverted rules are picked up for processing, rather than the entire initial set, so the number of retried rules may not match the number of rules that were initially processed.

[/only]

If a rule has not been converted, the log describes the reason for it:

| Reason (as displayed in the log) | Meaning |
|---|---|
| _No usable XQL translation is available for this rule yet. This can happen when the translation has not been produced yet or when the rule has been changed since the translation was generated._ | The rule source lacks the required XQL conversion mapping or the rule was modified after the conversion was generated. |
| _This rule is no longer available for conversion. The associated Prisma policy may have been deleted or is linked to a different Prisma tenant._ | The rule was not found in Prisma, because it was deleted or it is associated with another tenant. |

\
