##Overview
Entities are both objects and property values in Global Registry. For example, 'Jon Vellacott' is an entity of entity type 'person'. The properties and sub-entity-types of person are defined within [entity types](https://github.com/CruGlobal/global_registry/wiki/Entity-Types). Jon Vellacott has a 'first_name' property with a value of 'Jon'. He also has a sub-entity of type 'address', which in turn has a 'city' property with a value of 'London'. Think of entities as a JSON object, with a nested structure defined by entity_types. 


##Example API Calls
* [Search Entities](https://github.com/CruGlobal/global_registry/wiki/Search-Entities)
* [Get Entity](https://github.com/CruGlobal/global_registry/wiki/Get-Entity)
* [Add Entity](https://github.com/CruGlobal/global_registry/wiki/Add-Entity)
* [Update Entity](https://github.com/CruGlobal/global_registry/wiki/Update-Entity)
* [Delete Entity](https://github.com/CruGlobal/global_registry/wiki/Delete-Entity)

### Example JSON
```json
{
    "person": {
        "id": 5806637,
        "first_name": "John",
        "last_name": "Doe",
        "gender": "male",
        "address": {
            "id": 7176152,
            "country": "UK"
        },
        "client_integration_id": 123,
        "relationship:wife": {
            "person": 2056544
        },
        "relationship:ministry": [
            {
                "ministry": 1234,
                "role": "Team Leader"
            },
            {
                "ministry": 6786,
                "role": "Staff"
            }
        ]
    }
}
```
