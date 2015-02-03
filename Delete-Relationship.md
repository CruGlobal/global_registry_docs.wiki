## Request
Method | Endpoint
------ | --------
DELETE | /entities/{relationship_entity_id}

#### Parameters
Name | Type | Description
---- |:----:| -----------
{relationship_entity_id} | UUID<br>_required_ | UUID of an existing Relationship Entity

## Response

```
DELETE /entities/43d74164-554f-11e4-9093-4a5703049b5d
```

```json
{
  "entity": {
    "person_person_ministry_ministry": {
      "id": "43d74164-554f-11e4-9093-4a5703049b5d"
    }
  }
}
```

Note that the provided UUID must be that of the **relationship**, not the related entities (that is, a `relationship_entity_id`, not an `entity_id`).