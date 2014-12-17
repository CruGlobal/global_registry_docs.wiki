## Request

Method | Endpoint
------ | --------
GET    | `entity_types?access_token={your_api_key}&filters[field_type]=entity`

This returns all _root_ entity types; that is, those with no parent.

## Response

```
GET /entity_types?access_token={your_api_key}&filters[field_type]=entity
```

The `is_editable` attribute in the response shows if your [[System|Systems]] is authorized to update each entity type (correcting a misspelled name, for example). Once an entity type is in use (i.e., entities of that type have been added by any System), editing the type is disallowed.

```json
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