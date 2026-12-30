# Correlation Rules

Path: Cortex Cloud APIs > Cortex Platform > Correlation Rules
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cortex-platform/correlation-rules
Part: 4 of 6
## Insert or update Correlation Rules

> Insert new Correlation Rules or update existing Correlation Rules.\
> \
> **Note:** The correlation rule `rule_id` is tenant specific and can't be used across tenants. Inserting Correlation Rules with the same `rule_id` as an existing Correlation Rule on that tenant will overwrite the existing Correlation Rule.\
> \
> To create a new correlation rule, omit `rule_id`. If you specify a `rule_id` that doesn't exist on the tenant, the request fails for that rule.\
> \
> **Note:** This endpoint only applies to custom correlation rules, such as rules created in the UI or through the API. You can't create or update correlation rules installed from content packs (Marketplace).\
> \
> **Note:** Each correlation rule must include all required fields, even if you don't use them. For fields you don't use, send `null` or an empty value. The following required fields can't be empty: `name`, `xql_query`, `dataset`, `is_enabled`, `suppression_enabled`, and `execution_mode`. If a required field is missing, the request fails for that rule. The `action`, `alert_domain`, `alert_type`, `lookup_mapping`, and `rule_id` fields are optional.\
> \
> Some fields depend on the values of other fields. For example, `severity` is required when `action` is `ALERTS`, and `crontab` is required when `execution_mode` is `SCHEDULED`. Fields that don't apply to the rule must be `null` or empty. See the field descriptions for details.\
> \
> The request returns HTTP 200 if all rules succeed, 207 if some rules fail, and 400 if all rules fail. Each failed rule is listed in `errors` with its index in the request and the reason it failed.\
> \
> Requires the granular RBAC permission for this feature.

