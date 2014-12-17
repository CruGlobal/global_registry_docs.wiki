## Request

Method | Endpoint
------ | --------
GET    | `entity_types?access_token={your_api_key}&filters[field_type]=entity`

This returns all _root_ entity types; that is, those with no parent.

## Response

```
GET /entity_types?access_token={your_api_key}&filters[field_type]=entity
```

The `is_editable` attribute in the response indicates whether or not your [[System|Systems]] is authorized to update each entity type (correcting a misspelled name, for example). Once an entity type is in use (i.e., entities of that type have been added by any System), editing the type is disallowed.

```json
{
  "entity_types": [
    {
      "id": "a737a816-7412-11e4-92be-e7de486e5dba",
      "name": "person",
      "description": "Entity object to hold information about a person",
      "fields": [
        {
          "id": "a740308a-7412-11e4-92c1-8f55e068e2dd",
          "name": "first_name",
          "description": "Your official given name.",
          "field_type": "string",
          "is_editable": true
        },
        {
          "id": "a7b66e6c-7412-11e4-9323-d720a42ab386",
          "name": "address",
          "description": "Entity object to hold information related to an address",
          "fields": [
            {
              "id": "a7c0fc38-7412-11e4-932a-03d620f067b4",
              "name": "city",
              "description": "City/Town",
              "field_type": "string",
              "is_editable": true
            },
            ...
```