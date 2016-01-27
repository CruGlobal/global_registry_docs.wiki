## Request

Method | Endpoint
------ | --------
GET    | /measurement_types

#### Parameters

Any individual filter parameter is optional, but at least one is required to narrow the search results. If you do not specify `at_date` or `period_from`, the current period (today's day or month or year) is assumed.

Name | Type | Description
---- |:----:| -----------
filters[at_date] | date | Return measurements for this date only. Must be in the YYYY-MM-DD format.
filters[period_from]<br>filters[period_to] | date | Return measurements between these two periods, inclusive. Use the YYYY-MM format. If period_to is specified, then period_from must be specified as well.
filters[related_entity_type_id] | UUID | Return measurements for this specific entity type only.
filters[perm_link] | string | Only return Measurement Types that match this string in the perm_link field.
filters[created_by] | UUID | Return measurements created by this specific system only.
filters[created_at]<br>filters[updated_at] | date | Return measurements initially created (or most recently updated) on or after this date only. Use the YYYY-MM-DD format.
filters[dimension] | string | Return measurements with dimension that exactly matches this string.
filters[dimension:like] | string | Return measurements with dimension that contains this string (case insensitive)
show_detail | boolean<br>_optional_ | You can optionally pass an URL parameter of `show_detail=true`. Doing so will return `created_by` (a system_id) and `updated_at` (a timestamp) for each measurement.

## Response

```
GET /measurement_types?filters[at_date]=2014-07-04&filters[perm_link]=LMI&filters[related_entity_type_id]=332a1aec-f1fb-11e3-bcb3-12725f8f377c
```

In this example, results are filtered to show only measurements for 2014/7/4. This includes any _monthly_ measurements for 2014/7, and any _yearly_ measurements for 2014. The results are further filtered to show Measurement Types with a perm_link of "LMI", and measurements for a specific entity.

Note that all matching Measurement Types are still returned, even those with no measurements.

```json
{
  "measurement_types": [
    {
      "id": "672fbfc0-e0e6-11e3-8f08-12725f8f377c",
      "name": "ActualReportingNodes",
      "description": null,
      "perm_link": "LMI",
      "frequency": "monthly",
      "unit": "people",
      "related_entity_type_id": "896e2bae-e0d6-11e3-920e-12725f8f377c",
      "measurements": [
        {
          "id": "00d914dc-3fdd-11e4-ad72-12c37bb2d521",
          "period": "2014-07",
          "value": "3.0",
          "related_entity_id": "332a1aec-f1fb-11e3-bcb3-12725f8f377c"
        }
      ]
    },
    {
      "id": "678f31bc-e0e6-11e3-9c76-12725f8f377c",
      "name": "PossibleReportingNodes",
      "description": null,
      "perm_link": "LMI",
      "frequency": "monthly",
      "unit": "people",
      "related_entity_type_id": "896e2bae-e0d6-11e3-920e-12725f8f377c",
      "measurements": [
        {
          "id": "0a9e188c-3fdd-11e4-b129-12c37bb2d521",
          "period": "2014-07",
          "value": "3.0",
          "related_entity_id": "332a1aec-f1fb-11e3-bcb3-12725f8f377c"
        }
      ]
    },
    {
      "id": "67edd2a8-e0e6-11e3-a921-12725f8f377c",
      "name": "SL_NewStint",
      "description": null,
      "perm_link": "LMI",
      "frequency": "monthly",
      "unit": "people",
      "related_entity_type_id": "896e2bae-e0d6-11e3-920e-12725f8f377c",
      "measurements": [ ]
    },
    ...
```