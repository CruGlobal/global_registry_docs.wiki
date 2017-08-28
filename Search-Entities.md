## Request
Method | Endpoint
------ | --------
GET    | /entities

#### Query Parameters
Name | Type | Description
--- | :---: | ---
entity_type | string<br>_required_ | Type of the Entity to search for.<br>_Valid types can be discovered using the [[Get All Entity Types]] endpoint._
filters | array<br>_optional_ | Filters used to narrow the search results. Defined by entity types and values<br>Examples: <ul><li>`filters[first_name]=john`</li><li>`filters[address][country]=UK`</li><li>`filters[last_name]=Doe&filters[address][country]=UK`</li></ul> [[More on filters|Entity-Filters]]
filters[owned_by] | string<br>_optional_ | Determines which system within the Global Registry to search.<br>Valid values:<ul><li>`all` _returns a detailed view with all values set by all systems_</li><li>`system_uuid` _Return data from the specified system only_</li><li>`system_permalink` _Return data from the specified system only_</li><li>`(blank)` _Utilize Single Best Record to combine data from multiple systems_</li></ul>_Defaults to Single Best Record (SBR) if omitted_
ruleset | string<br>_optional_ | Specify an SBR ruleset. Note that this may apply extra filters.<br>_Default is `default`, see `filters[owned_by]` above._
fields | string<br>_optional_ | A comma-separated list of attributes to return for each entity.<br>_Defaults to all except :relationships_<br>[[More on fields|Entity-Fields]]
levels | integer<br>_optional_ | How many descendant generations of this entity_type to return (for example, ministries and sub-ministries)<br>_Default `0`, none_
page | integer<br>_optional_ | Which page of results to return.<br>_Default `1`_
per_page | integer<br>_optional_ | Number of results to return in one page.<br>_Default `25`_, _Max `1000`_
order | string<br>_optional_ | Set the sort order for the response. Multiple orders can be separated by commas.<br>Examples: <ul><li>`first_name desc`</li><li>`last_name desc,first_name`</li></ul><br>Note that you may have to URL encode the spaces: `first_name%20desc`
## Response
```json
{
    "entities": [
        {
            "person": {
                "id": "a369af52-013c-4329-928d-b53386998bdb",
                "first_name": "John",
                "last_name": "Doe",
                "gender": "male",
                "address": {
                    "id": "15ac2458-d2e8-4997-ae95-324c8890d444",
                    "country": "UK",
                    "client_integration_id": "456",
                },
                "client_integration_id": "123",
                "relationship:wife": {
                    "person": "a30ee0aa-1b70-47f0-b155-3a838ef876e4"
                },
                "relationship:ministry": [
                    {
                        "ministry": "2e1f417d-bc74-491c-9c76-84670cbe40d0",
                        "role": "Team Leader"
                    },
                    {
                        "ministry": "883b2056-f31a-48c9-8f30-95fb7d2f56df",
                        "role": "Staff"
                    }
                ]
            }
        },
        {
            "person": {
                "id": "a30ee0aa-1b70-47f0-b155-3a838ef876e4",
                "first_name": "Jane",
                "last_name": "Doe",
                "gender": "female",
                "address": {
                    "id": "73bcf6f6-0ebb-4cb4-ba2d-952fa78c2f3a",
                    "country": "UK",
                    "client_integration_id": "789"
                },
                "client_integration_id": "436"
            }
        }
    ],
    "meta": {
        "total": 62,
        "from": 1,
        "to": 2,
        "page": 1,
        "total_pages": 31
    }
}
```

## Examples

Search for all `team` Entities
```
GET /entities?entity_type=team
```

Search for all `team` Entities and return the second page of results
```
GET /entities?entity_type=team&page=2
```

Search for all `person` Entities where `first_name` is equal to John and `country` is the UK
```
GET /entities?entity_type=person&filters[first_name]=john&filters[address][country]=UK
```