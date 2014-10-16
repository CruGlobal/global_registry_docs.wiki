## Request

Method | Endpoint
------ | --------
POST   | /systems/reset_access_token?id={system_id}

#### Parameters

Name | Type | Description
---- |:----:| -----------
id={system_id} | UUID<br>_optional_ | UUID of an existing System

## Response

```
POST /systems/reset_access_token?id=cd200e6a-3eb6-11e4-ad02-e77b65b8fe30
```

```json
{
    "system": {
        "access_token": "your_new_access_token",
        "id": "cd200e6a-3eb6-11e4-ad02-e77b65b8fe30",
        ...
        "updated_at": "2014-09-19T18:22:35.892Z"
    }
}
```

#### Error Responses

If the {system_id} is malformed, the API will return HTTP 400 (Bad Request).

If you are `"root": false` and you present a valid {system_id} other than your own, the API will return HTTP 400 (Bad Request).

If a System with {system_id} does not exist, or if the id parameter is not provided, the API will reset your System's `access_token` instead.
