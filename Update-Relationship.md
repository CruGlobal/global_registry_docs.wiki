## Request
Method | Endpoint
------ | --------
PUT    | /entities/{relationship_entity_id}

#### Parameters
Name | Type | Description
---- |:----:| -----------
{relationship_entity_id} | UUID<br>_required_ | UUID of an existing Relationship Entity
full_response | boolean<br>_optional_ | Returns the [[full response|Get-Entity]] that would come from a `GET` request for the Relationship Entity you have just updated.

This can be useful to add or change attributes (fields) of the relationship itself. For example,

```json
{
  "entity": {
    "person_person_ministry_ministry": {
      "team_role": "leader"
    }
  }
}
```

Note that the provided UUID must be that of the **relationship**, not the related entities (that is, a `relationship_entity_id`, not an `entity_id`).