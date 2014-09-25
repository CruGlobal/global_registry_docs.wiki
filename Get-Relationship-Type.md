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
GET /relationship_types/d89e0eea-dc46-11e3-8a30-12768b82bfd5
```

```json
{
    "relationship_type": {
        "fields": [
            {
                "field_type": "string",
                "id": "00c15746-ecce-11e3-b0bc-12768b82bfd5",
                "name": "role"
            },
            {
                "description": "the personal responsibility center for this staff member (in this ministry). ",
                "field_type": "string",
                "id": "7887b138-0837-11e4-83ce-12543788cf06",
                "name": "staff_account"
            },
            {
                "field_type": "datetime",
                "id": "9d098c5c-0837-11e4-b0f2-12543788cf06",
                "name": "date_joined_staff"
            },
            {
                "field_type": "datetime",
                "id": "a9e33f40-0837-11e4-80cd-12543788cf06",
                "name": "date_left_staff"
            },
            {
                "description": "The staff members account in this ministries donation system",
                "field_type": "string",
                "id": "c8bde348-0837-11e4-8183-12543788cf06",
                "name": "designation"
            }
        ],
        "id": "d89e0eea-dc46-11e3-8a30-12768b82bfd5",
        "relationship1": {
            "entity_type": "person",
            "relationship_name": "person"
        },
        "relationship2": {
            "entity_type": "ministry",
            "relationship_name": "ministry"
        },
        "relationship_entity_type_id": "d89d7714-dc46-11e3-905f-12768b82bfd5"
    }
}
```

#### Error Responses

If the :relationship_type_id is malformed, the API will return HTTP 400 (Bad Request).

If a Relationship Type with :relationship_type_id does not exist, the API will return HTTP 404 (Not Found).