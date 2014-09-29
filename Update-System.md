## Request

Method | Endpoint
------ | --------
PUT    | /systems/{system_id}

#### Parameters

Name | Type | Location | Description
---- |:----:|:--------:| -----------
{system_id} | UUID<br>_required_ | uri | System id
full_response | boolean<br>_optional_ | uri | similar behavior to [Update Entity](https://github.com/CruGlobal/global_registry/wiki/Update-Entity)

#### Request Body

This is a JSON example that shows the possible attributes that can be changed:

```json
{
    "system": {
        "name": "System Name",
        "associated_ministry_entity_id": "01234567-89ab-cdef-0123-456789abcdef",
        "systems_i_trust": "01234567-89ab-cdef-0123-456789abcdef",
        "contact_name": "John Smith",
        "contact_email": "john.smith@example.com"
    }
}
```

## Response

```
PUT /systems/cd200e6a-3eb6-11e4-ad02-e77b65b8fe30?full_response=false
```

```json
{
    "system": {
        "id": "cd200e6a-3eb6-11e4-ad02-e77b65b8fe30"
    }
}
```

If an update occurred, the API will return HTTP 200 (OK).

#### Error Responses

If the {system_id} is malformed, the API will return HTTP 400 (Bad Request).

If the `name` is already taken by some other System, the API will return HTTP 400 (Bad Request).

If a System with {system_id} does not exist, the API will update your System instead (the one associated with your `access_token`).
