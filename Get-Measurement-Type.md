## Request

Method | Endpoint
------ | --------
GET    | /measurement_types/{measurement_type_id}

#### Parameters

Name | Type | Description
---- |:----:| -----------
{measurement_type_id} | UUID<br>_required_ | UUID of an existing Measurement Type

## Response

```
GET /measurement_types/65ab2428-e0e6-11e3-bcd2-12725f8f377c
```

```json
{
    "measurement_type": {
        "description": null,
        "frequency": "monthly",
        "id": "65ab2428-e0e6-11e3-bcd2-12725f8f377c",
        "measurements": [
            {
                "id": "9de80f0c-4290-11e4-870f-12c37bb2d521",
                "period": "2014-09",
                "related_entity_id": "941d89ce-f6c4-11e3-a27c-12725f8f377c",
                "value": "2.0"
            },
            {
                "id": "b1ae247e-426b-11e4-84f6-12c37bb2d521",
                "period": "2014-09",
                "related_entity_id": "87cbea42-3f5a-11e4-8d22-12c37bb2d521",
                "value": "2.0"
            },
            ...
        ],
        "name": "New Staff",
        "perm_link": "LMI",
        "related_entity_type_id": "896e2bae-e0d6-11e3-920e-12725f8f377c",
        "unit": "people"
    },
    "meta": {}
}
```

#### Error Responses

If the {measurement_type_id} is malformed, the API will return HTTP 400 (Bad Request).

If a Measurement Type with {measurement_type_id} does not exist, the API will return HTTP 404 (Not Found).
