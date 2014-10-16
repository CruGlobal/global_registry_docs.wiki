## Request

Method | Endpoint
------ | --------
PUT    | /entities/{entity_id}

#### Parameters

Name | Type | Description
---- |:----:| -----------
{entity_id} | UUID<br>_required_ | UUID of an existing Entity
full_response | boolean<br>_optional_ | similar behavior to [[Update Entity]]

#### Request Body

In this example, we create a marriage relationship between a husband ({entity_id} parameter of the PUT request) and wife (mentioned in the JSON below).

```json
{
    "entity": {
        "person": {
            "wife:relationship": {
                "person": "77d483f4-508c-11e4-b8da-1fd48c4c6c72",
                "client_integration_id": "44"
            }
        }
    }
}
```

## Response

```
PUT /entities/1fd0d9d8-554f-11e4-908b-4a5703049b5d?full_response=true
```

```json
{
    "entity": {
        "person": {
            "id": "1fd0d9d8-554f-11e4-908b-4a5703049b5d",
            "first_name": "John",
            "last_name": "Doe",
            "gender": "Male",
            "address": { "id": "1fd36554-554f-11e4-908f-4a5703049b5d", "country": "USA" },
            "wife:relationship": {
                "person": "77d483f4-508c-11e4-b8da-1fd48c4c6c72",
                "relationship_entity_id": "43d74164-554f-11e4-9093-4a5703049b5d",
                "client_integration_id": "44"
            },
            "client_integration_id": "123"
        }
    },
    "meta": { }
}
```
