## Request

Method | Endpoint
------ | --------
GET    | /relationship_types

#### Parameters

Any individual filter parameter is optional, but at least one is required to narrow the search results.

Name | Type | Description
---- |:----:| -----------
filters[created_at] | array | something...
filters[updated_at] | array | something...
filters[between] | array | something...
filters[involving] | array | something...
filters[:relationship_type_field] | array | Any field of a Relationship Type can be the subject of a filter. For example, `filters[relationship2][entity_type]=person`