## Request
Method | Endpoint
------ | --------
PUT    | /entities/:entity_id

#### Parameters
Name | Type | Location | Description
--- | :---: | :---: | ---
:entitiy_id | integer<br>_required_ | uri | Entity id

#### Request Body
`Content-Type` header must be set to `application/json`.
Request body contains the json of the Entity to be updated.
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
				"country": "USA"
			},
			"client_integration_id": 123
		}
    }
}
```

## Response
The updated entity object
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
				"country": "USA"
			},
			"client_integration_id": 123
		}
    }
}
```
