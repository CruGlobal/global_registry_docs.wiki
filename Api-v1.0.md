The base url for all the API calls is [https://api.leadingwithinformation.com/](https://api.leadingwithinformation.com/). The API generally (though not perfectly) follows the REST standards for `GET`, `PUT`, `PATCH`, `POST` and `DELETE`.  Every request must include an access token. All responses are in JSON format.

## Authorization
Access to the Global Registry is managed through an access token. This access token must be supplied with every request.

#### Authorization Header
> Recommended
The first method for supplying the access token is through an Authorization HTTP header. The format is `Authorization: Bearer xxxxxxxxx` where `xxxxxxxxx` is replaced with your actual access token.
Example:
```http
Authorization: Bearer abcdefghijklmnopqrstuvwxyz0123456789
```

#### Query string parameter
The second method for supplying the access token is through a query parameter added to all requests. The format is `access_token=xxxxxxxxx` where `xxxxxxxxx` is replaced with your actual access token.
Example:
```
GET https://api.leadingwithinformation.com/entities/12345678?access_token=abcdefghijklmnopqrstuvwxyz0123456789
```

## Example Action Call

### index

Calls to the index action use the GET method
```sh
"https://api.leadingwithinformation.com/{endpoint}?access_token={your_access_token}"
```

## Supported Endpoints
Endpoint | Description
--- | --- 
[enitity_types](https://github.com/CruGlobal/global_registry/wiki/Entity-Types) | Entity types roughly correspond to *tables* in a regular database schema, and also *columns* in those tables. Examples of entity types include 'person', 'team', etc. This endpoint exposes all the functionality needed to manipulate entity types.
[entities](https://github.com/CruGlobal/global_registry/wiki/Entities) | Entities roughly correspond to *rows* and *values* in a regular database table. This endpoint exposes all the functionality needed to manipulate entity types.
enum_values | Entity types that correspond to database columns have a `field_type`. If the `field_type` is `enum` then you need to specify where to find the valid values. That's what this endpoint is for.
relationship_types | This endpoint allows you to define a type of relationship that can exist between two entities (e.g. husband/wife, mother/daughter)
relationships | This endpoint establishes the relationship between two entities.
[subscriptions](https://github.com/CruGlobal/global_registry/wiki/Subscriptions-API) | Use this endpoint to subscribe to changes to entities of a specific type.
systems | List of systems that are potentially pushing data into GR

## Pagination
By default results are paginated and show the first 25 entries. 
