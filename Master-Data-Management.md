# Master Data Management

The Global Registry has some planned ["Master Data Management"](https://en.wikipedia.org/wiki/Master_data_management) (MDM) features. Here's an overview of how they work.

## Overview

### Person to Master Person relationship

Each `person` entity will be have a relationship to a `master_person` entity. That `master_person` entity represents a group of entities that have been fuzzy matched together taking into account email addresses, phone numbers, addresses and names.

It uses a table of common nicknames and also considers the likely gender of the people based on their first names to try to avoid matching likely married couples.

However, there can be both false positives (two people the system thinks are fuzzy matched together but are different), and false negatives (two people are really the same but the system doesn't know it). For that reason, the entity matching in the Global Registry should not be used in cases that require strong matching (e.g. authentication and authorization).

### Person entity merging

Within a group of person entities that have been fuzzy matched together, the MDM system also tries to combine the person entities themselves. It can merge two person entities together as long as there isn't a system that is associated with both. Once a person is merged with another one, Global Registry retains the old id and will forward get/update requests to the old id to the new entity.

## Technical details

### Fuzzy matching on person create

When you create a new person entity, Global Registry will attempt to fuzzy matching it with another existing person and will return back as the id of the created entity that fuzzy matched entity. The new data you pushed for that entity may cause more entity merging as a secondary effect as well if it allows the system to make new associations.

When an entity is merged, the Global Registry will send an entity merge (ID change) notification if your system is subscribed to it (see below).

### Fuzzy matching on person update (and entity merging)

When you update a person entity (or a child entity of a person that relates to the person's contact information), the MDM system will re-calculate the fuzzy matching for that person entity after the update has taken place. That may result in the entity you updated being merged with a new one and its primary id changed (though a forwarding id will be retained and subscribed systems will be notified).

### Retrieving and updating merged entities

If your system is not subscribed to Global Registry notifications and/or your system is not listening for the merge notifications and your system is retaining the Global Registry ID's for entities, then you may end up attempting to retrieve or update a merged entity. If that happens, Global Registry will return entity with its `id` set to its new ID. The same will happen if you do an update of an entity using the old id (the update will succeed).

However, if you retrieve a list of entities using the `/entities?entity_type={{entity_type}}` endpoint, all of the ids of the returned entities will be their new ids, not their old ids.

### Querying master person data

Master person data is stored in Global Registry as relationships between entities, specifically between `person` entities and `master_person` entities. To query those relationships, do the following:

The MDM data is created by the Global Registry itself, but it creates the data linked to a special internal GR system called named the "mdm" system. To query MDM data, it's helpful to get the id number of the MDM system, via  `GET /systems/mdm`. You may also want to get the id of the relationship between `person` and `master_person` which you can get via `GET /entity_types?filters[name]=master_person`.

Once you have the MDM system id then getting just the master person id for a given person can be retrieved via a call like this:

`GET /entities/{{person_entity_id}}?filters[owned_by]={{mdm_system_id}}` which would return a result like this:
```
{
  "entity": {
    "person": {
      "id": "ce3d3f2c-3192-11e6-9488-acbc327a88b9",
      "master_person:relationship": [
        {
          "master_person": "3347c19a-ac52-464a-aacf-644cedbf79a0",
          "relationship_entity_id": "f67c11d2-2f32-11e6-8137-acbc327a88b9"
        }
      ]
    }
  },
  "meta": {}
}
```

You can likewise retrieve the list of person ids for a given master person by querying
`GET /entities/{{master_person_entity_id}}?filters[owned_by]={{mdm_system_id}}` which would give something like this:
```
{
  "entity": {
    "master_person": {
      "id": "3347c19a-ac52-464a-aacf-644cedbf79a0",
      "person:relationship": [
        {
          "person": "7f19f372-2581-11e5-b241-12543788cf06",
          "relationship_entity_id": "eed80d50-2f32-11e6-8137-acbc327a88b9"
        },
        {
          "person": "dbea3d4a-5a17-11e4-bec4-12543788cf06",
          "relationship_entity_id": "f79fbc6c-2f32-11e6-8137-acbc327a88b9"
        }
      ]
    }
  },
  "meta": {}
}
```

### Subscribing to master person data updates

This assumes that your system is set subscribed to updates for the `person` entity type (see the [Subscriptions API](https://github.com/CruGlobal/global_registry_docs/wiki/Subscriptions-API) for how to subscribe).

When the Global Registry determines that two person entities are likely the same person (and they don't share a system in common), then it will merge the two entities and post a subscription message with the following content where `old_id` and `new_id` would be the actual old/new ids for the merged entity:
```
{
  "action":"merge"
  "old_id":"74f5d64e-3193-11e6-9488-acbc327a88b9",
  "new_id":"4cea5cc8-bf02-11e5-a16d-1228c4aab4b9"
}
```

When the Global Registry thinks that a group of entities are likely the same entity (they all map to the same `master_person`), but that group of two or more entities has one or more systems in common that would prevent any of them from getting merged, then it will send each system that has entities in that group a message like this:
```
{
  "action":"likely_duplicates",
  "entities":[
    {"client_integration_id":"1","entity_id":"073f440e-5729-11e5-91d8-12543788cf06"},
    {"client_integration_id":"2","entity_id":"ce3d3f2c-3192-11e6-9488-acbc327a88b9"},
    {"client_integration_id":"3","entity_id":"7f19f372-2581-11e5-b241-12543788cf06"},
  ]
}
```

It's the responsibility of each individual system to look at that group of two or more likely duplicated items and decide what to do with them, which may involve deleting some and consolidating information into a primary one.
