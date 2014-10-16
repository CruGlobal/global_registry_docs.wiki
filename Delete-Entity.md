## Request

Method | Endpoint
------ | --------
DELETE | /entities/{entity_id}

#### Parameters

Name | Type | Description
---- |:----:| -----------
{entity_id} | UUID<br>_required_ | UUID of an existing Entity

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
