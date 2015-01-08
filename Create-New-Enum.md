## Newer method

Creating a new template for enumerations (that is, a fixed list of possible values) is similar to creating any other [[Entity Type|Create-New-Entity-Type]]. The field_type is "enum", and the list of possible enum_values must be provided as well.

Also, the UUID of a root Entity Type like `person` or `ministry` must be provided as the parent_id.

As with other Entity Types, you may provide a description.

```
POST /entity_types
```

```json
{
    "entity_type": {
        "name": "search_engine",
        "field_type": "enum",
        "parent_id": "{UUID of person Entity Type}",
        "description": "Name of your favorite Web search engine",
        "enum_values": [ "Google", "Baidu", "Yahoo!", "Bing" ]
    }
}
```

## Older method

Creating an enum used to be a three-step process:

  1. Create the enum_values Entity Type
  2. Create the enum Entity Type
  3. Create the list of possible values (Entities)

#### Create the enum_values Entity Type

```
POST /entity_types
```

Note that the UUID of the [[Entity Type|Entity-Types]] named `_enum_values` must be provided as the parent_id here:

```json
{
    "entity_type": {
        "name": "search_engine",
        "field_type": "enum_values",
        "parent_id": "{UUID of _enum_values Entity Type}",
        "description": "Root level search engine entity type to store enum values"
    }
}
```

The response will contain an id (in UUID form) for the newly created Entity Type. This UUID will be needed in the next step below.

#### Create the enum Entity Type

```
POST /entity_types
```

Note that the UUID of a root Entity Type like `person` or `ministry` must be provided as the parent_id here.

Also, the best practice is to give this enum the same name as the corresponding enum_values above.

Finally, the UUID of the corresponding enum_values above must be provided as the enum_values_type_id here:

```json
{
    "entity_type": {
        "name": "search_engine",
        "field_type": "enum",
        "parent_id": "{UUID of person Entity Type}",
        "description": "Name of your favorite Web search engine",
        "enum_values_type_id": "{UUID of corresponding enum_values Entity Type}"
    }
}
```

#### Create the list of possible values (Entities)

```
POST /entities
```

```json
{
    "entity": {
        "_enum_values": {
            "search_engine": [ "Google", "Baidu", "Yahoo!", "Bing" ]
        }
    }
}
```

Note that this same transaction may be used to add to an existing list:

```json
{
    "entity": {
        "_enum_values": {
            "search_engine": "DuckDuckGo"
        }
    }
}
```