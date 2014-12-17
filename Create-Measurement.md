## Request

Method | Endpoint
------ | --------
POST   | /measurements

#### Request Body

The POST body usually contains `period`, `related_entity_id`, and `measurement_type_id`, and must contain a `value`. If `period` is omitted, the value of the earliest existing measurement period will be replaced. If `related_entity_id` and/or `measurement_type_id` is omitted, the existing measurement in the proper period will be replaced.

An optional string, `dimension`, may also be provided to further distinguish measurements.

```json
{
  "measurement": {
    "period": "2001-09",
    "value": "42",
    "related_entity_id": "98c7fad8-d6ab-11e3-9b16-12725f8f377c",
    "measurement_type_id": "1059f844-f1a5-11e3-93d1-12725f8f377c"
  }
}
```

## Response

```json
{
  "measurements": [
    {
      "id": "70c38954-45c2-11e4-96f6-12c37bb2d521",
      "period": "2001-09",
      "value": "42.0",
      "related_entity_id": "98c7fad8-d6ab-11e3-9b16-12725f8f377c"
    }
  ]
}
```

#### Error Responses

If `value` is omitted, the API will return HTTP 400 (Bad Request).

If the `id` or `related_entity_id` are malformed, the API will return HTTP 400 (Bad Request).
