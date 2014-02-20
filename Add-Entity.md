   | &nbsp;   
--- | ---
**Type:** | POST
**Request:** | `entities?entity_type=person&access_token={YOUR_API_KEY}&filters[address][country]=UK`
Note: | If you supply a client_integration_id and the entity already exist, Global Registry will do an update.


**Post Data**(application/json):
```javascript
{
    "entity": {
        "person": {
            "first_name": "Jon",
            "last_name": "Vellacott",
            "address": {
                "country": "UK"
            },
            "client_integration_id": "1"
        }
    }
}
```

**Response:**
```javascript
{
    "person": {
        "id": 7178700,
        "parent_id": null,
        "first_name": "Jon",
        "last_name": "Vellacott",
        "address": {
            "id": 7178703,
            "country": "UK"
        },
        "client_integration_id": 1
    }
}
```
