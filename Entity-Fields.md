## Entity Fields

The `GET /entities` endpoint supports the ability to return a subset of the available fields (attributes) for each entity. If you mention only the fields you want, the response will be smaller and easier to parse.

Note, however, that the order of fields in the response can not be controlled.

### Comma-separated List

Mention all desired fields in one comma-separated list:

`fields=first_name,last_name,address.*`

If the fields parameter is repeated, only the last occurrence will be honored.

