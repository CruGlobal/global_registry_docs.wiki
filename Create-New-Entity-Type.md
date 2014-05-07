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
        "parent_id": "d0d86c43-311e-476f-81a5-9877aae4b4d8"
    }
}
```
**Response:**
```javascript
{
    "entity_type": {
        "id": "62a92574-44f1-4161-a230-81f598ad660d",
        "name": "favourite_colour",
        "field_type": "string",
        "parent_id": "d0d86c43-311e-476f-81a5-9877aae4b4d8"
    }
}
```

When creating a root level entity, omit the parent_id field.

####`field_type` must be one of the following
field_type | description
--- | ---
boolean | Standard boolean type, will be rendered as a JSON boolean value
integer | When json is output, anything with a field_type of `integer` will be rendered as such
decimal | Standard float / double type, will be rendered as a JSON number value
string | Normal string type data that can be of any length. Technically you can use `string` for all your values, but doing so makes it harder to validate input
date | Dates should be in YYYY-MM-DD format (e.g. 2012-12-30)
datetime | Use this when storing a value that includes date and time. Format should be YYYY-MM-DD HH:MM:SS (e.g. 2013-12-05 19:22:56). Times should be normalized to UTC time
enum & enum_values | This type of field stores a list of valid values for something. For example, gender should always be 'Male' or 'Female' (unless you're facebook). To enforce this, we create an entity_type called `gender` with a field_type of `enum_values`. Then on the `person` entity_type, there is a field (child entity_type) also called `gender` with a field_type of `enum`
email | String that follows valid email address format restrictions