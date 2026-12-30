# Feed Integrations

Path: Cortex XSIAM Developer Guide > Cortex XSIAM Development Guide > Integrations and scripts > Advanced topics > Feed Integrations
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam-developer-guide/cortex-xsiam-development-guide/integrations-and-scripts/advanced-topics/feed-integrations
Products: cortex-xsiam
Summary: Cortex XSIAM guidance for developing feed integrations.
Feed integrations retrieve indicators from feeds such as TAXII and Office 365.

See the [Office 365 feed integration example](https://github.com/demisto/content/tree/master/Packs/FeedOffice365/Integrations/FeedOffice365).

Feed integrations follow the same development process as other integrations. They also require additional configuration parameters and APIs.

### Feed integration naming convention

Feed integration `id`, `name`, and `display` fields must end with `Feed`. This convention helps users identify the integration's purpose.

### Required feed integration parameters

Include these parameters in every feed integration YAML file:

```yaml
- display: Fetch indicators
  name: feed
  defaultvalue: true
  type: 8
  required: false
- display: Indicator Reputation
  name: feedReputation
  defaultvalue: feedInstanceReputationNotSet
  type: 18
  required: false
  options:
  - None
  - Good
  - Suspicious
  - Bad
  additionalinfo: Indicators from this integration instance will be marked with this
    reputation.
- display: Source Reliability
  name: feedReliability
  defaultvalue: F - Reliability cannot be judged
  type: 15
  required: true
  options:
  - A - Completely reliable
  - B - Usually reliable
  - C - Fairly reliable
  - D - Not usually reliable
  - E - Unreliable
  - F - Reliability cannot be judged
  additionalinfo: Reliability of the source providing the intelligence data.
- display: ""
  name: feedExpirationPolicy
  defaultvalue: indicatorType
  type: 17
  required: false
  options:
  - never
  - interval
  - indicatorType
  - suddenDeath
- display: ""
  name: feedExpirationInterval
  defaultvalue: "20160"
  type: 1
  required: false
- display: Feed Fetch Interval
  name: feedFetchInterval
  defaultvalue: "240"
  type: 19
  required: false
- display: Bypass exclusion list
  name: feedBypassExclusionList
  defaultvalue: ""
  type: 8
  required: false
  additionalinfo: When selected, the exclusion list is ignored for indicators from
    this feed. This means that if an indicator from this feed is on the exclusion
    list, the indicator might still be added to the system.
```

Set `defaultvalue` for `feedReputation`, `feedReliability`, `feedExpirationPolicy`, and `feedFetchInterval` based on the feed source.

### Configure incremental feed integrations

Incremental feeds retrieve only indicators that the third-party vendor identifies as new or modified. Cortex XSIAM labels all indicators from these feeds as new or modified.

Incremental feeds often fetch by time range. For example, a daily feed can provide indicators from the previous day. An immutable feed can provide indicators from a specified search date.

Add `feedIncremental` to identify an incremental feed. If users should not change this setting, set `hidden` to `true` and `defaultValue` to `true`.

```yaml
- additionalinfo: Incremental feeds pull only new or modified indicators that have been sent from the integration. The determination if the indicator is new or modified happens on the third-party vendor's side, so only indicators that are new or modified are sent to Cortex XSIAM. Therefore, all indicators coming from these feeds are labeled new or modified.
  defaultvalue: 'true'
  display: Incremental feed
  hidden: true
  name: feedIncremental
  required: false
  type: 8
```

If the feed supports incremental and non-incremental modes, make this parameter visible. In the feed code, inspect `feedIncremental` to apply the appropriate retrieval logic.

Examples of incremental feeds:

* [AutoFocus Feed](https://github.com/demisto/content/blob/master/Packs/AutoFocus/Integrations/FeedAutofocus/FeedAutofocus.py)
* [DHS Feed v2](https://github.com/demisto/content/blob/master/Packs/FeedDHS/Integrations/DHSFeedV2/DHSFeedV2.py)

### Feed integration commands

Every feed integration requires at least three commands:

* `test-module` — Runs when users select **Test** in the integration configuration panel.
* `<product-prefix>-get-indicators` — Replace `<product-prefix>` with the product or vendor name. For example, a Microsoft Intune integration could use `msintune-get-indicators`. Fetch a limited set of indicators and display them in the War Room.
* `fetch-indicators` — Requests feed data, formats it for Cortex XSIAM, and creates indicators. If indicator fetching is enabled, Cortex XSIAM runs this command at the configured fetch interval.

### Create indicators with `demisto.createIndicators()`

Use `demisto.createIndicators()` in `fetch-indicators`. This example is from an existing feed integration:

```python
def main():
    params = demisto.params()

    client = Client(params.get('insecure'),
                    params.get('proxy'))

    command = demisto.command()
    demisto.info(f'Command being called is {command}')
    # Switch case
    commands = {
        'test-module': module_test_command,
        'tor-get-indicators': get_indicators_command
    }
    try:
        if demisto.command() == 'fetch-indicators':
            indicators = fetch_indicators_command(client)
            # we submit the indicators in batches
            for b in batch(indicators, batch_size=2000):
                demisto.createIndicators(b)
        else:
            readable_output, outputs, raw_response = commands[command](client, demisto.args())
            return_outputs(readable_output, outputs, raw_response)
    except Exception as e:
        raise Exception(f'Error in {SOURCE_NAME} Integration [{e}]')
```

The `batch` function comes from `CommonServerPython`. `fetch_indicators_command` returns indicators, which are passed to `demisto.createIndicators` in batches.

### Feed indicator objects

Pass indicator objects to `demisto.createIndicators`. For example:

```python
{
    "value": value,
    "type": raw_json['type'],
    "rawJSON": raw_json,
    "fields": {'recordedfutureevidencedetails': lower_case_evidence_details_keys},
    "score": score
}
```

The object keys and values are:

#### `Value`

Required. The indicator value, for example, `"8.8.8.8"`.

#### `Type`

Required. The Cortex XSIAM indicator type, for example, `"IP"`. Use the `FeedIndicatorType` class from `CommonServerPython` to populate this field. The class includes the available Cortex XSIAM indicator types.

```python
class FeedIndicatorType(object):
    """Type of Indicator (Reputations), used in TIP integrations"""
    Account = "Account"
    CVE = "CVE"
    Domain = "Domain"
    DomainGlob = "DomainGlob"
    Email = "Email"
    File = "File"
    FQDN = "Domain"
    MD5 = "File MD5"
    SHA1 = "File SHA-1"
    SHA256 = "File SHA-256"
    Host = "Host"
    IP = "IP"
    CIDR = "CIDR"
    IPv6 = "IPv6"
    IPv6CIDR = "IPv6CIDR"
    Registry = "Registry Key"
    SSDeep = "ssdeep"
    URL = "URL"
```

#### `rawJson`

Required. Include `"value"`, `"type"`, and other unmodified indicator data from the feed source.

#### `fields`

Optional. Maps values to existing Cortex XSIAM indicator fields. Use the field's `cliname` as the key. To view existing fields:

1. In Cortex XSIAM, go to **Settings** → **Configurations** → **Object Setup** → **Indicators**, then select **Fields**.
2. To inspect a field, select **Edit**.\
   Its `cliname` appears as `machinename`.

#### `relationships`

Optional. Contains a dictionary of relationship values. Create relationships in either of these ways:

* When creating an indicator.
* Separately, without an associated indicator.

In both cases, use `demisto.createIndicators`.

To create a relationship:

1.  Create an `EntityRelationship` object with relationship data. If multiple relationships exist, append each `EntityRelationship` object to a list.

    Use one of the existing [relationship names](../../indicators/relationships.md).

    For details, see [entity relationship](../../indicators/relationships.md).
2. Use `to_indicator()` to convert each object, or list of objects, to the required format.
3.  If the relationship belongs to an indicator, add the converted list to the indicator relationship key.

    If the relationship is not attached to an indicator, create a dummy indicator with the value `$$DummyIndicator$$`. Add the converted list to its relationship key.

> **Note:** For `File` indicators with multiple hashes, use the corresponding `fields` to associate every hash with one object. Supported fields are `md5`, `sha1`, `sha256`, `sha512`, and `ssdeep`. You can use any supported hash as the `File` indicator value.
