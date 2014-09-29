## Overview

Creating a new template for enumerations (that is, a fixed list of possible values) is a three-step process:

  1. Create the enum_values entity_type
  2. Create the enum entity_type
  3. Create the list of possible values (entities)

#### Create the enum_values entity_type

```
POST /entity_types
```

Note that the UUID of the [[Entity Type|Entity-Types]] named `_enum_values` must be provided as the parent_id here:

```json
{
    "entity_type": {
        "name": "home_page",
        "field_type": "enum_values",
        "parent_id": "{UUID of _enum_values}",
        "description": "Root level home page entity type to store enum values"
    }
}
```

#### Create the enum entity_type

```
POST /entity_types
```

```json
{
    "entity_type": {
        "name": "home_page",
        "field_type": "enum",
        "parent_id": "2b84cbb4-346a-11e4-a730-9fc0edfa3a36",
        "description": "URL of your home page",
        "enum_values_type_id": "d6f9af46-440f-11e4-b53f-3b8a90188156"
    }
}
```

#### Create the list of possible values (entities)

```
POST /entities
```

```json
{
    "entity": {
        "_enum_values": {
            "home_page": [ "Yahoo!", "Google" ]
        }
    }
}
```