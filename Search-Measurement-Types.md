## Request

Method | Endpoint
------ | --------
GET    | /measurement_types

#### Parameters

Any individual filter parameter is optional, but at least one is required to narrow the search results.

Name | Type | Description
---- |:----:| -----------
filters[at_date] | date | Return measurements for this date only. Must be in the YYYY-MM-DD format.
filters[period_from]<br>filters[period_to] | date | Return measurements between these two periods, inclusive. Use the YYYY-MM format. If period_to is specified, then period_from must be specified as well.
filters[related_entity_id] | UUID | Return measurements for this specific entity only.
filters[perm_link] | string | Only return Measurement Types that match this string in the perm_link field.

## Response

```
GET /measurement_types?filters[at_date]=2014-09-25
```

In this example, results are filtered to show only measurements for 2014/9/25. This includes any _monthly_ measurements for 2014/9, and any _yearly_ measurements for 2014.

Note that all Measurement Types are still returned, even those with no measurements. To shorten this list, use a perm_link filter.

```json
...
```