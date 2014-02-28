## Request
Method | Endpoint
------ | --------
DELETE | /entities/:entity_id

#### Parameters
Name | Type | Location | Description
--- | :---: | :---: | ---
:entitiy_id | integer<br>_required_ | uri | Entity id

## Response
```
DELETE /entities/5806637
```
```json
{
    "entity": {
        "person": {
            "id": 5806637
        }
    }
}
```
