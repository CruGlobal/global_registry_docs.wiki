## Request

Method | Endpoint
------ | --------
POST   | /measurements

#### Request Body

`period`, `value`, `related_entity_id`, and `measurement_type_id` are all required. If `period` is omitted, the value of the earliest existing measurement period will be replaced.

In this JSON example,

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