## Request
Method | Endpoint
------ | --------
GET    | /entities

#### Query Parameters
Name | Type | Description
--- | :---: | ---
entity_type | string<br>_required_ | Type of the Entity to search for.<br>_Valid types can be discovered using the [Entity Types](https://github.com/CruGlobal/global_registry/wiki/Entity-Types) endpoint._
filters | array<br>_optional_ | Filters used to narrow the search results. Defined by entity types and values<br>Examples: <ul><li>`filters[first_name]=john`</li><li>`filters[address][country]=UK`</li><li>`filters[last_name]=Doe&filters[address][country]=UK`</li></ul>
filters[owned_by] | string<br>_optional_ | Determines which system within the Global Registry to search.<br>Valid values:<ul><li>`all` _returns a detailed view with all values set by all systems_</li><li>`system_uuid` _Return data from the specified system only_</li><li>`(blank)` _Utilize Single Best Record to combine data from multiple systems_</li></ul>_Defaults to Single Best Record if omitted_
page | integer<br>_optional_ | Which page of results to return.<br>_Default `1`_
per_page | integer<br>_optional_ | Number of results to return in one page.<br>_Default `25`_, _Max `1000`_

## Response
```json
{
    "entities": [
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
        },
        {
            "person": {
                "id": 2056544,
                "first_name": "Jane",
                "last_name": "Doe",
                "gender": "female",
                "address": {
                    "id": 7176153,
                    "country": "UK"
                },
                "client_integration_id": 436
            }
        }
    ],
    "meta": {
        "total": 62,
        "from": 1,
        "to": 25,
        "page": 1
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
