## Request

Method | Endpoint
------ | --------
GET    | /measurement_types

## Response

```
GET /measurement_types
```

Note that by default, measurements for the current time period are also returned.

The `dimension` attribute of measurements will be shown, if present.

```json
{
    "measurement_types": [
        {
            "description": null,
            "frequency": "monthly",
            "id": "672fbfc0-e0e6-11e3-8f08-12725f8f377c",
            "measurements": [
                {
                    "id": "d4fce802-426b-11e4-8539-12c37bb2d521",
                    "period": "2014-09",
                    "related_entity_id": "332a1aec-f1fb-11e3-bcb3-12725f8f377c",
                    "value": "1.0"
                },
                {
                    "id": "d4fddfc8-426b-11e4-853a-12c37bb2d521",
                    "period": "2014-09",
                    "related_entity_id": "352284b0-f1fb-11e3-8906-12725f8f377c",
                    "value": "1.0"
                },
                ...
            ],
            "name": "ActualReportingNodes",
            "perm_link": "LMI",
            "related_entity_type_id": "896e2bae-e0d6-11e3-920e-12725f8f377c",
            "unit": "people",
            "is_editable": true
        },
        ...
```