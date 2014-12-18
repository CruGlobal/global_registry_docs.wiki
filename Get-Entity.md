## Request

Method | Endpoint
------ | --------
GET    | /entities/{entity_id}

#### Parameters

Name | Type | Description
---- |:----:| -----------
{entitiy_id} | UUID<br>_required_ | UUID of an existing Entity

## Response

```
GET /entities/fc30455b-a488-4aac-a791-f6692f627fbc
```
```json
{
    "entity": {
        "person": {
            "id": "fc30455b-a488-4aac-a791-f6692f627fbc",
            "first_name": "John",
            "last_name": "Doe",
            "gender": "Male",
            "address": {
                "id": "6d8992e6-7908-4140-874d-02825cb3c730",
                "country": "UK",
                "parent_id": "fc30455b-a488-4aac-a791-f6692f627fbc"
            },
            "client_integration_id": "123"
        }
    }
}
```

#### Error Responses

If an Entity with {entity_id} does not exist, the API will return HTTP 404 (Not Found).