# Master Data Management

We are in the process of building in ["Master Data Management"](https://en.wikipedia.org/wiki/Master_data_management) (MDM) features into the Global Registry. Once the features are deployed, Global Registry will perform fuzzy matching between entities (initially just "person" entities) so that we can get a unified view of people across our different systems.

Here's and overview of how the MDM features would work:

## Fuzzy matching on person create

## Fuzzy matching on person update (and entity merging)

## Retrieving and updating merged entities (forwarding ids)

## Querying master person data

Master person data is stored in Global Registry as relationships between entities, specifically between `person` entities and `master_person` entities. To query those relationships, do the following:

1. First do `GET /entity_types?filters[name]=master_person` which will return the master person entity type as well as information for the relationship between `person` and `master_person` (including the `id` field for its `relationship_type`).
2. Then 

## Marking entities as not duplicated

## Splitting off a merged entity
