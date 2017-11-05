## Entity Fields

The `GET /entities` endpoint supports the ability to return a subset of the available fields (attributes) for each entity. If you mention only the fields you want, the response will be smaller and easier to parse.

Note, however, that the order of fields in the response can not be controlled. Also, fields with an empty value or no value are never returned in the response.

### Comma-separated List

Mention all desired fields in one comma-separated list with no spaces:

`fields=first_name,last_name`

If the fields parameter is repeated, only the last occurrence will be honored.

To return all sub-fields of a field like address or email_address, use the glob syntax:

`fields=first_name,last_name,address.*`

### Relationships

Mention all desired relationships in the same list:

`fields=first_name,last_name,ministry:relationship,wife:relationship`

Use the glob syntax to return all relationships:

`fields=first_name,last_name,*:relationship`

Specifying `fields=*` does **not** return any relationships. For all fields and all relationships, you must explicitly state:

`fields=*,*:relationship`

(which is the same as omitting the `fields` parameter entirely.)

### Special Fields

The `id` and `parent_id` fields, which indicate the hierarchy of entities, may be mentioned in the `fields=` list to be explicitly included in the response. If you specify `fields=*`, you also get these fields.

The `client_integration_id` field, however, is **always** returned when it has a value; mentioning or omitting it in `fields=` has no effect.

### Relationship Entities
If the requested entity is a relationship entity, the two sides of the relationship are returned with default fields populated. The set of fields to return in each is not, at present, configurable.
