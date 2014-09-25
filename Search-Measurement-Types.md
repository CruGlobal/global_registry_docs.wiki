## Request

Method | Endpoint
------ | --------
GET    | /measurement_types

#### Parameters

Any individual filter parameter is optional, but at least one is required to narrow the search results.

Name | Type | Description
---- |:----:| -----------
filters[at_date] | date | something...
filters[period_from]<br>filters[period_to] | date | something...
filters[related_entity_id] | UUID | something...

## Response

```
GET /measurement_types?filters[at_date]=2014-09-25
```

In this example, results are filtered to show only Measurement Types containing measurements for 2014/9/25. This includes monthly measurements for 2014/9, and yearly measurements for 2014.

```json
...
```