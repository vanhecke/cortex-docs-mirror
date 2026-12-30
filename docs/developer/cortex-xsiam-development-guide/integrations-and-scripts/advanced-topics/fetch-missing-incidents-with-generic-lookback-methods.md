# Fetch missing issues with generic lookback methods

Path: Cortex XSIAM Developer Guide > Cortex XSIAM Development Guide > Integrations and scripts > Advanced topics > Fetch missing issues with generic lookback methods
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam-developer-guide/cortex-xsiam-development-guide/integrations-and-scripts/advanced-topics/fetch-missing-incidents-with-generic-lookback-methods
Products: cortex-xsiam
Summary: Use the generic lookback methods to retrieve issues that a fetch-incidents run missed in Cortex XSIAM.
In Cortex XSIAM, the `fetch-incidents` command creates issues. Cortex XSIAM then groups related issues into cases. During a `fetch-incidents` run, some edge-case scenarios can cause you to miss issues from a third-party product.

> **Note:** This command creates issues and not cases.

The most common scenarios are:

* **Indexing issues in the product:** For example, issue A was created before issue B, but only issue B was indexed. The `fetch-incidents` command fetches only issue B. If issue A is indexed after the fetch runs, the next fetch starts from the creation time of issue B and skips issue A.
* **An update to the issue information:** Some implementations of `fetch-incidents` use a query filter to fetch only specific issues. An issue that did not match the query was not fetched. If the issue is later updated so that it matches the query, `fetch-incidents` does not pull the updated issue because the fetch time window has already passed.

### Configure the `look_back` parameter

The `look_back` parameter sets how far back in time, in minutes, `fetch-incidents` looks for issues. Use the `look_back` parameter to get issues that were created earlier but indexed only a few minutes ago.

The `LastRun` object stores the following fields for the lookback methods:

* `time`: The start time for the next fetch call, as in a regular fetch.
* `limit`: The maximum number of issues to retrieve in the next fetch. If the current fetch run has the same `start_time` as the last fetch, the `limit` field increases by the value of the `limit` instance parameter. Issues retrieved in the last fetch are then filtered out. The `get_fetch_run_time_range()` method determines the `start_time` value.
* `found_incident_ids`: The IDs of issues fetched in previous runs. The lookback methods use these IDs to filter out duplicates in the next runs.

### Generic issue lookback methods

The following generic methods implement lookback. For more information about the generic lookback methods, see [CommonServerPython](https://xsoar.pan.dev/docs/reference/api/common-server-python).

* `get_fetch_run_time_range()`: Calculates and returns the time range for the fetch, based on the last run object and other parameters. If the `look_back` parameter is defined, the start time is always greater than or equal to `now - look_back`.
* `filter_incidents_by_duplicates_and_limit()`: Filters out duplicate issues after the third-party API call returns the issues. In the indexing scenario, after issue A is indexed, the next fetch gets issues A and B. The `filter_incidents_by_duplicates_and_limit()` method filters out issue B because issue B was already fetched.
* `update_last_run_object()`: Updates the existing last run object and returns the updated object. The method gets the found IDs from the `get_found_incident_ids()` helper. The method gets the new time and limit from the `create_updated_last_run_object()` helper.

> **Note:** If more issues than the limit remain after duplicates are filtered out, `fetch-incidents` gets only up to the limit number of issues.

### Lookback helper methods

The generic lookback methods use the following helpers internally. Do not call these helpers directly when you implement `fetch-incidents` in an integration.

* `get_latest_incident_created_time()`: Returns the latest creation time from a list of issues and the created time field.
* `remove_old_incidents_ids()`: Removes old issue IDs from the last run object to keep the object from growing too large.
* `get_found_incident_ids()`: Returns a list of newly fetched issue IDs. The last run object stores the list. The next `fetch-incidents` call uses the list to filter out duplicates.
* `create_updated_last_run_object()`: Creates a new last run object with a new time and limit for the next fetch.

### Fetch issues with lookback example

```python
def fetch_incidents(params: dict):

    incidents = []

    fetch_limit_param = params.get('limit')
    look_back = int(params.get('look_back', 0))
    first_fetch = params.get('first_fetch')
    time_zone = params.get('time_zone', 0)

    last_run = demisto.getLastRun()

    # If the start time in the current fetch is the same as the start time in the previous fetch, the fetch_limit may be different from the fetch_limit_param.
    fetch_limit = last_run.get('limit') or fetch_limit_param

    # It's important to get here the end_fetch_time to pass it into the update_last_run_object function.
    start_fetch_time, end_fetch_time = get_fetch_run_time_range(last_run=last_run, first_fetch=first_fetch,
                                                                look_back=look_back, timezone=time_zone)

    # Here you insert functions for building the query and sending the API call to get the incidents. For example:
    query = build_query(start_fetch_time, end_fetch_time, fetch_limit)
    incidents_res = get_incidents_request(query)

    incidents = filter_incidents_by_duplicates_and_limit(incidents_res=incidents_res, last_run=last_run,
                                                         fetch_limit=fetch_limit_param, id_field='incident_id')

    last_run = update_last_run_object(last_run=last_run, incidents=incidents, fetch_limit=fetch_limit_param,
                                      start_fetch_time=start_fetch_time, end_fetch_time=end_fetch_time, look_back=look_back, 
                                      created_time_field='created', id_field='incident_id')

    demisto.incidents(incidents)
    # Each incident passed to demisto.incidents() is created as an issue in Cortex XSIAM.
    demisto.setLastRun(last_run)
```

### Lookback usage notes

* Use the lookback methods in whatever combination your integration needs.
* You can also use the generic methods for a regular `fetch-incidents` implementation without lookback.
* If you increase the `look_back` value by `k` minutes, you can get duplicate issues for the `k` minutes that overlap with the previous fetch.
