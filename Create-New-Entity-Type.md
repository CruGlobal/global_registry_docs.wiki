   | &nbsp;   
--- | ---
**Type:** | POST
**Request:** | `entity_types?access_token={your_api_key}`

**Post Data**(application/json):
```javascript
{
    "entity_type": {
        "name": "favourite_colour",
        "field_type": "string",
        "parent_id": "1"
    }
}
```
**Response:**
```javascript
{
    "entity_type": {
        "name": "favourite_colour",
        "field_type": "string",
        "parent_id": "1"
    }
}
```

When creating a root level entity, omit the parent_id field
