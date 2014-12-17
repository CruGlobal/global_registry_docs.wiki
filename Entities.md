## Overview

Entities are both objects and property values in Global Registry. For example, 'Jon Vellacott' is an entity of entity type 'person'. The properties and sub-entity-types of person are defined within [[Entity Types]]. Jon Vellacott has a 'first_name' property with a value of 'Jon'. He also has a sub-entity of type 'address', which in turn has a 'city' property with a value of 'London'. Think of entities as a JSON object, with a nested structure defined by entity_types. 

## Example API Calls

* [[Search Entities]]
* [[Get Entity]]
* [[Create Entity]]
* [[Update Entity]]
* [[Delete Entity]]

### Example JSON
```json
{
    "person": {
        "id": "0f7dc5f6-74e8-11e4-970b-4bf86076adc6",
        "first_name": "John",
        "last_name": "Doe",
        "gender": "Male",
        "address": {
            "id": "0f80db60-74e8-11e4-970f-bb25c971b073",
            "country": "UK",
            "parent_id": "0f7dc5f6-74e8-11e4-970b-4bf86076adc6"
        },
        "client_integration_id": "123",
        "wife:relationship": {
            "person": "30b10e18-74e8-11e4-9635-1791ec99107e",
            "relationship_entity_id": "17338ec4-74e9-11e4-9642-b7ff857fc4e1",
            "client_integration_id": "124"
        },
        "ministry:relationship": [
            {
                "ministry": "12345678-74e8-11e4-9635-1791ec99107e",
                "team_role": "Leader",
                "relationship_entity_id": "23456789-74e9-11e4-9642-b7ff857fc4e1",
                "client_integration_id": "125"
            },
            {
                "ministry": "90abcdef-74e8-11e4-9635-1791ec99107e",
                "team_role": "Staff",
                "relationship_entity_id": "34567890-74e9-11e4-9642-b7ff857fc4e1",
                "client_integration_id": "126"
            }
        ]
    }
}
```