This returns all _root_ entity types; that is, those with no parent.

   | &nbsp;   
--- | ---
**Type:** | GET
**Request:** | `entity_types?access_token={your_api_key}&filters[field_type]=entity`

**Response:**
```javascript
{
    "entity_types": [
        {
            "id": 1,
            "name": "person",
            "fields": [
                {
                    "id": 67,
                    "name": "account_number"
                },
                {
                    "id": 49,
                    "name": "address",
                    "fields": [
                        {
                            "id": 50,
                            "name": "city"
                        },
                    ...
```
