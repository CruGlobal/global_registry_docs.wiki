# Master Data Management

We are in the process of building in ["Master Data Management"](https://en.wikipedia.org/wiki/Master_data_management) (MDM) features into the Global Registry. Once the features are deployed, Global Registry will perform fuzzy matching between entities (initially just "person" entities) so that we can get a unified view of people across our different systems.

At a high level, the MDM features would do two things:

1. Each `person` entity will be have a relationship to a `master_person` entity. That `master_person` entity represents a group of entities that have been fuzzy matched together taking into account email addresses, phone numbers, addresses and names. It uses a table of common nicknames and also considers the likely gender of the people based on their first names to try to avoid matching likely married couples. However, there can be both false positives (two people the system thinks are fuzzy matched together but are different), and false negatives (two people are really the same but the system doesn't know it). For that reason, the entity matching in the Global Registry should not be used in cases that require strong matching (e.g. authentication and authorization).

2. Each 

Here's and overview of how the MDM features would work:

## Fuzzy matching on person create

When you create a new person entity, Global Registry will attempt to fuzzy matching it with another existing person and will return back as the id of the created entity that fuzzy matched entity. The new data you pushed for that entity may cause more entity merging as a secondary effect as well if it allows the system to make new associations.

## Fuzzy matching on person update (and entity merging)

## Retrieving and updating merged entities (forwarding ids)

## Querying master person data

Master person data is stored in Global Registry as relationships between entities, specifically between `person` entities and `master_person` entities. To query those relationships, do the following:

The MDM data is created by the Global Registry itself, but it creates the data linked to a special internal GR system called named the "mdm" system. To query MDM data, it's helpful to get the id number of the MDM system, via  `GET /systems/mdm`. You may also want to get the id of the relationship between `person` and `master_person` which you can get via `GET /entity_types?filters[name]=master_person`.

Once you have the MDM system id then getting just the master person id for a given person can be retrieved via a call like this: `GET /entities/{{person_entity_id}}?filters[owned_by]={{mdm_system_id}}`. You can likewise retrieve the list of person ids for a given master person by querying `GET /entities/{{master_person_entity_id}}?filters[owned_by]={{mdm_system_id}}`.

## Marking entities as not duplicated

{"action":"likely_duplicates","entities":[{"client_integration_id":"erin2","entity_id":"073f440e-5729-11e5-91d8-12543788cf06"},{"client_integration_id":"3","entity_id":"ce3d3f2c-3192-11e6-9488-acbc327a88b9"}]}
## Splitting off a merged entity
