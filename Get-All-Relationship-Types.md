## Request

Method | Endpoint
------ | --------
GET    | /relationship_types

## Response

```
GET /relationship_types
```

```json
{
    "relationship_types": [
        {
            "fields": [],
            "id": "2c82ceda-346a-11e4-a7c1-2344fd6feb74",
            "relationship1": {
                "entity_type": "person",
                "relationship_name": "husband"
            },
            "relationship2": {
                "entity_type": "person",
                "relationship_name": "wife"
            },
            "relationship_entity_type_id": "2c8244ec-346a-11e4-a7c0-e3d3f75d53d0",
            "is_editable": true
        },
        ...
    ],
    "meta": {
        "from": 1,
        "page": 1,
        "to": 2,
        "total": 2,
        "total_pages": 1
    }
}
```