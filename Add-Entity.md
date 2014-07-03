## Request
Method | Endpoint
------ | --------
POST   | /entities

#### Request Body
`Content-Type` header must be set to `application/json`.
Post body contains the json of the Entity to be added.
```json
{
    "entity": {
        "person": {
            "first_name": "John",
            "last_name": "Doe",
            "gender": "male",
            "client_integration_id": "123",
            "address": {
                "country": "UK",
                "client_integration_id": "456"
            }
        }
    }
}
```
> *Note:* If the `client_integration_id` included in the entity already exists in the Global Registry (from your system), an update will occur instead.

## Response
```json
{
    "entity": {
        "person": {
            "id": "d79c57ef-2ae3-4101-9301-65e397c8160e",
            "client_integration_id": "123",
            "address": {
                "id": "1a312c8b-c3e0-4c62-b8af-37bf7c3bea41",
                "client_integration_id": "456"
            }
        }
    }
}
```
