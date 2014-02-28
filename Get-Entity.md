## Request
Method | Endpoint
------ | --------
GET    | /entities/:entity_id

#### Parameters
Name | Type | Location | Description
--- | :---: | :---: | ---
:entitiy_id | integer<br>_required_ | uri | Entity id

## Response
```
GET /entities/5806637
```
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
			"client_integration_id": 123
		}
    }
}
```

#### Error Responses
If an Entity with `entity_id ` does not exist, the API will respond with a HTTP 404 response.
> Currently, the API responds with a HTTP 200 OK with null content if the entity_id is not found. This is a bug #11 and will be fixed.
