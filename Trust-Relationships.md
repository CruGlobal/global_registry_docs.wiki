There are certain use cases where it is necessary for one system to completely trust another system's data. One example of this is when System B wants to be automatically notified of any people added to System A, then also add those people in System B (this is often seen in an on-boarding process).

To facilitate this, System A can create a `TrustRelationship` indicating that it trusts System B.

## Create

Method | Endpoint
------ | --------
POST   | /systems/trust_relationships

#### Parameters

Name | Type | Description
---- |:----:| -----------
trusted_system_id | uuid | Id of the system that you want to grant full read-only access to. You can obtain this id by querying the `/systems` endpoint.
source_system_id | uuid<br>_optional_ | If a root system is sending this request it can optionally specify the `source_system_id` as well to create a trust relationship on behalf of another system.

#### Request Body - JSON

`Content-Type` header must be set to `application/json`.
Post body contains the JSON of the Entity to be added.
```json
{
    "trust_relationship": {
        "trusted_system_id": "95ce076d-8444-41a1-8184-090893aa5f5f"
    }
}
```

#### Response

```json
{
    "trust_relationship": {
        "id": "d79c57ef-2ae3-4101-9301-65e397c8160e"
    }
}
```

## List

Method | Endpoint
------ | --------
GET   | /systems/trust_relationships

#### Response

```json
{
  "trust_relationships": [
    {
      "id": "d79c57ef-2ae3-4101-9301-65e397c8160e",
      "source_system_id": "2cbf287c-4c23-11e5-ac84-129bd0521531",
      "trusted_system_id": "a6c9f15c-d554-11e3-8283-12725f8f377c"
    }
  ]
}
```