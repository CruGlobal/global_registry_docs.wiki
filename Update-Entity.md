   | &nbsp;   
--- | ---
**Type:** | PUT
**Request:** | `entities/7178700/?entity_type=person&access_token={YOUR_API_KEY}`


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
