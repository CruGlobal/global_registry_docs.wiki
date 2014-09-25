## Request

Method | Endpoint
------ | --------
GET    | /relationship_types/:relationship_type_id

#### Parameters

Name | Type | Location | Description
---- |:----:|:--------:| -----------
:relationship_type_id | UUID<br>_required_ | uri | UUID of an existing Relationship Type

## Response

```
GET /relationship_types/2c7fac5a-346a-11e4-a7bf-6ffe51d55f13
```

```json
{
    "relationship_type": {
        "fields": [],
        "id": "2c7fac5a-346a-11e4-a7bf-6ffe51d55f13",
        "relationship1": {
            "entity_type": "person",
            "relationship_name": "person"
        },
        "relationship2": {
            "entity_type": "ministry",
            "relationship_name": "ministry"
        },
        "relationship_entity_type_id": "2c7f1010-346a-11e4-a7be-3b1fd9c1ee85"
    }
}
```

#### Error Responses

If the :relationship_type_id is malformed, the API will return HTTP 400 (Bad Request).

If a Relationship Type with :relationship_type_id does not exist, the API will return HTTP 404 (Not Found).