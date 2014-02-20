   | &nbsp;   
--- | ---
**Type:** | GET
**Request:** | `entities?entity_type=person&access_token={YOUR_API_KEY}&filters[address][country]=UK`
(note the filters query string parameter)

**Response:**
```javascript
{
    "entities": [
        {
            "id": 7176149,
            "parent_id": null,
            "first_name": "Jon",
            "last_name": "Vellacott",
            "address": {
                "id": 7176152,
                "country": "UK"
            },
            "client_integration_id": 1
        },
        {
            "id": 7176155,
            "parent_id": null,
            "first_name": "Chontelle",
            "last_name": "Vellacott",
            "client_integration_id": 2,
            "middle_name": "Louise",
            "address": {
                "id": 7176160,
                "country": "UK"
            }
        },...
    "meta": {
        "total": 62,
        "from": 1,
        "to": 25,
        "page": 1
    }
}
```
