## Request

Method | Endpoint
------ | --------
GET    | /enum_values?enum_field_type_id={entity_type_id}

#### Parameters

Name | Type | Location | Description
---- |:----:|:--------:| -----------
enum_field_type_id | UUID<br>_required_ | uri | The id of an entity_type whose field_type is 'enum'

## Response

```
GET /enum_values?enum_field_type_id=2bf4f5ec-346a-11e4-a770-6765c0dfc026
```

In this example, the id of the enum named 'gender' is provided. The API returns the following JSON, which lists the possible enum_values:

```json
{
    "enum_values": [
        {
            "created_by": "2b7d2daa-346a-11e4-a72f-1307c105e6f5",
            "enum_field_type": {
                "description": "'Male' or 'Female'",
                "field_type": "enum",
                "id": "2bf4f5ec-346a-11e4-a770-6765c0dfc026",
                "name": "gender"
            },
            "enum_values_type": {
                "description": "Root level gender entity type to store enum values",
                "enum_values": [
                    "Male",
                    "Female"
                ],
                "field_type": "enum_values",
                "id": "2bee68b2-346a-11e4-a76c-f38c275b54e6",
                "name": "gender"
            },
            "id": "2bf6e1ea-346a-11e4-a772-bf955bd9cda5"
        }
    ]
}
```

Note, however, that querying the [[Entities]] endpoint can be simpler:

```
GET /entities?entity_type=gender
```

#### Error Responses

If the enum_field_type_id is malformed or is not provided, the API will return HTTP 400 (Bad Request).
