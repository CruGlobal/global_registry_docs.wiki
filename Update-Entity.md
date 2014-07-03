## Request
Method | Endpoint
------ | --------
PUT    | /entities/{entity_id}

#### Parameters
Name | Type | Location | Description
--- | :---: | :---: | ---
entitiy_id | integer<br>_required_ | uri | Entity id
full_response | boolean<br>_optional_ | uri | You can optionally pass a url parameter of `full_response=true`. Doing so will cause the Global Registry to return the [full response](https://github.com/CruGlobal/global_registry/wiki/Get-Entity) that would come from a `GET` request for the entity you have just created. This is useful in cases where you find yourself updating an entity, then immediately requesting the entity back to see what other systems have on file for it, or perhaps to get the global registry id of a newly created relationship.

>*Note:* The request body and response for an update request are exactly the same as a [create request](https://github.com/CruGlobal/global_registry/wiki/Add-Entity).