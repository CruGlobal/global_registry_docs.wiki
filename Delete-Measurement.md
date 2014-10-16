## Request

Method | Endpoint
------ | --------
DELETE | /measurements/{measurement_id}

#### Parameters

Name | Type | Description
---- |:----:| -----------
{measurement_id} | UUID<br>_required_ | UUID of an existing Measurement

## Response

```
DELETE /measurements/b7dab338-45c4-11e4-96f7-12c37bb2d521
```

```json
{
  "measurement": {
    "id": "b7dab338-45c4-11e4-96f7-12c37bb2d521",
    "period": "2001-08",
    "value": "43.0",
    "related_entity_id": "98c7fad8-d6ab-11e3-9b16-12725f8f377c"
  }
}
```

#### Error Responses

If the {measurement_id} is malformed, the API will return HTTP 400 (Bad Request).

If a Measurement with {measurement_id} does not exist, the API will return HTTP 404 (Not Found).