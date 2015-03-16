## Request

Method | Endpoint
------ | --------
POST   | /relationship_types

#### Request Body

The POST body must contain `entity_type1_id`, `relationship1`, `entity_type2_id`, and `relationship2`. It may additionally contain a list of relationship attributes (fields).

`entity_type1_id` and `entity_type2_id` are the UUIDs of the [[Entity Types]] being related. `relationship1` and `relationship2` describe the roles of each Entity.

In this example, we create a type of mentoring relationship between two people. One person is called the 'master' and the other the 'apprentice'. A field named 'vocation' further describes the nature of the mentorship.

```json
{
    "relationship_type": {
        "entity_type1_id": "a737a816-7412-11e4-92be-e7de486e5dba",
        "relationship1": "master",
        "entity_type2_id": "a737a816-7412-11e4-92be-e7de486e5dba",
        "relationship2": "apprentice",
        "fields": [
            {
                "name": "vocation",
                "field_type": "string",
                "description": "Area of mentorship"
            }
        ]
    }
}
```

## Response

If a new Relationship Type is created, the response code will be `201` and the response body will be similar to the below.

```json
{
    "relationship_type": {
        "id": "3a55ef10-cc0e-11e4-bfbe-87dda0c8f2bb",
        "relationship_entity_type_id": "3a53af16-cc0e-11e4-bfbd-87252eaabf2d",
        "relationship1": {
            "entity_type": "person",
            "relationship_name": "master"
        },
        "relationship2": {
            "entity_type": "person",
            "relationship_name": "apprentice"
        },
        "fields": [
            {
                "id": "3a588216-cc0e-11e4-bfbf-834fe85c5da6",
                "name": "vocation",
                "description": "Area of mentorship",
                "field_type": "string",
                "is_editable": true
            }
        ],
        "is_editable": true
    }
}
```

It will then be possible to [[create|Create Relationship]] a `master:relationship` or `apprentice:relationship` between one person and another.