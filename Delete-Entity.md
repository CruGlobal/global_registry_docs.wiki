## Request
Method | Endpoint
------ | --------
DELETE | /entities/{entity_id}

#### Parameters
Name | Type | Location | Description
--- | :---: | :---: | ---
{entity_id} | integer<br>_required_ | uri | Entity id

## Response
```
DELETE /entities/06b1ee5a-3dcc-11e4-9a01-872af2407abc
```
```json
{
    "entity": {
        "person": {
            "id": "06b1ee5a-3dcc-11e4-9a01-872af2407abc"
        }
    }
}
```
