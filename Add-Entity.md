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
			"address" {
				"country": "UK"
			},
		}
    }
}
```
> *Note:* If `client_integration_id` is included in the entity and already exists in the Global Registry, an update will occur instead.

## Response
```json
{
    "entity": {
		"person": {
			"id": 5806637,
			"first_name": "John",
			"last_name": "Doe",
			"gender": "male",
			"address" {
				"id": 7176152,
				"country": "UK"
			},
		}
    }
}
```
