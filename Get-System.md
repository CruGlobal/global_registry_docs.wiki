## Request

Method | Endpoint
------ | --------
GET    | /systems/{system_id}

#### Parameters

Name | Type | Location | Description
---- |:----:|:--------:| -----------
{system_id} | UUID<br>_required_ | uri | System id

## Response

```
GET /systems/4686168e-3f37-11e4-a741-12c37bb2d521
```

```json
{
    "system": {
        "access_token": "your_access_token",
        "created_at": "2014-09-18T13:25:36.678Z",
        "id": "4686168e-3f37-11e4-a741-12c37bb2d521",
        "is_trusted": false,
        "name": "mark knutsen",
        "root": false,
        "systems_i_trust": [],
        "updated_at": "2014-09-18T13:27:19.308Z"
    }
}
```

Note that if you are `"root": false` and you are not querying your own System, the API will only return the id, name, created_at, updated_at, and systems_i_trust fields.

#### Error Responses

If the {system_id} is malformed, the API will return HTTP 400 (Bad Request).

If a System with {system_id} does not exist, the API will return results for your System instead (the one associated with your `access_token`).
