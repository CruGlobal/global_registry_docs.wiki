## Request
Method | Endpoint
------ | --------
PUT    | /entities/{entity_id}

#### Parameters
Name | Type | Location | Description
--- | :---: | :---: | ---
entitiy_id | integer<br>_required_ | uri | Entity id
full_response | boolean<br>_optional_ | uri | You can optionally pass a url parameter of `full_response=true`. Doing so will cause the Global Registry to return the [full response](https://github.com/CruGlobal/global_registry/wiki/Get-Entity) that would come from a `GET` request for the entity you have just created. This is useful in cases where you find yourself updating an entity, then immediately requesting the entity back to see what other systems have on file for it, or perhaps to get the global registry id of a newly created relationship.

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
