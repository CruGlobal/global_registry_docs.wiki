The `create` endpoint will attempt to match the record being posted with existing data and perform an update rather than create a new entity. There are a number of ways a match can be detected. See [[Entity Matching]] for more information. 

## Request

Method | Endpoint
------ | --------
POST   | /entities

#### Parameters

Name | Type | Description
---- |:----:| -----------
full_response | boolean<br>_optional_ | You can optionally pass a url parameter of `full_response=true`. Doing so will cause the Global Registry to return the [[full response|Get-Entity]] that would come from a `GET` request for the entity you have just created. This is useful in cases where you find yourself creating or updating an entity, then immediately requesting the entity back to see what other systems have on file for it.

#### Request Body - JSON

`Content-Type` header must be set to `application/json`.
Post body contains the JSON of the Entity to be added.
For entities with a field type of `entity`, a `client_integration_id` is required.
```json
{
    "entity": {
        "person": {
            "first_name": "John",
            "last_name": "Doe",
            "gender": "Male",
            "client_integration_id": "123",
            "address": {
                "country": "UK",
                "client_integration_id": "456"
            }
        }
    }
}
```

#### Request Body - XML

`Content-Type` header must be set to `application/xml`.
Post body contains the XML of the Entity to be added.
```xml
<entity>
  <person>
    <first-name>John</first-name>
    <last-name>Doe</last-name>
    <gender>male</gender>
    <client-integration-id>123</client-integration-id>
    <address>
      <country>UK</country>
      <client-integration-id>456</client-integration-id>
    </address>
  </person>
</entity>
```
> *Note:* If the `client_integration_id` included in the entity already exists in the Global Registry (from your system), an update will occur instead.

## Response

If an update occurred (based on client_integration_id) the response code will be `200`. If a new record was created, the response code will be `201`. The response body will be the same in either case.

```json
{
    "entity": {
        "person": {
            "id": "d79c57ef-2ae3-4101-9301-65e397c8160e",
            "client_integration_id": "123",
            "address": [
                {
                    "id": "1a312c8b-c3e0-4c62-b8af-37bf7c3bea41",
                    "client_integration_id": "456"
                }
            ]
        }
    }
}
```
**OR**
```xml
<entity>
  <person>
    <id>d79c57ef-2ae3-4101-9301-65e397c8160e</id>
    <client-integration-id>123</client-integration-id>
    <address>
      <id>1a312c8b-c3e0-4c62-b8af-37bf7c3bea41</id>
      <client-integration-id>456</client-integration-id>
    </address>
  </person>
</entity>
```
