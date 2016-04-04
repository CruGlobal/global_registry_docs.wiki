## Request

Method | Endpoint
------ | --------
GET    | /systems/{system_id}

#### Parameters

Name | Type | Description
---- |:----:| -----------
{system_id} | permalink or UUID<br>_required_ | permalink or UUID of an existing System

## Response

```
GET /systems/14e696a6-e443-11e4-8e77-12c37bb2d521
```

```json
{
    "system": {
        "id": "14e696a6-e443-11e4-8e77-12c37bb2d521",
        "name": "mark test",
        "created_at": "2015-04-16T14:15:49.256Z",
        "updated_at": "2015-04-16T14:16:21.523Z",
        "contact_name": "Mark Knutsen",
        "contact_email": "mark.knutsen@cru.org",
        "permalink": "mark_test",
        "root": false,
        "is_trusted": false,
        "access_token": "your_access_token",
        "trusted_ips": [
            "208.31.255.33"
        ]
    }
}
```

Note that if you are `"root": false` and you are not querying your own System, the API will only return the id, name, created_at, updated_at, contact_name, contact_email, and permalink fields.

#### Error Responses

If the {system_id} is malformed, the API will return HTTP 400 (Bad Request).

If you mention a UUID that does not exist, the API will return results for your System instead (the one associated with your `access_token`). Therefore, to discover your own System id if you don't know it, issue a request like this:

```
GET /systems/deadbeef-dead-beef-dead-beefdeadbeef
```