#Relationships

Entities are related to other entities using relationships. These are slightly more complicated that simple parent-child entity relationahips, but allow for much more flexability. Just as the entity structure is defined by the entity_type, relationships are defined by their corresponding relationship_type.
***
![](http://www.global-registry.org/docs/images/Relationships.png)

In this example, a person entity is being related to another person entity (by marriage). The two entities do not have to be of the same type, but they do have to match the types defined in the relaitonship type. A relationship entity is automatically created, allowing you to treat the relationship like an entity.
***

##Relationship Type
The relationship_type defines which two entity_types are being related - and how each entity refers to the other entity (husband/wife)

##Creating Relationship Types
You are free to add as many relationship types as you need. The easiest way to add a new relatinoship type is using UI on the Enitty Types page Select one of the entity types and add a relationship to the second entity type. You can also add relationship types using the API.

##The _relationship entity type
The relationship type also tells you the id of the relationship entity type. This enitity is automatically created and stored under the _relationship root entity. But in every other way this is a normal entity type. You can add fields, child entities and measurements to this entity - just like any other entity. For example you, in a person<-->ministry relationship, you might add a role field.

##Relationship
The relationship object relates two entities together. The two entities must match the entity_types defined in the relationship_type. It also tells you the id of the automatically created _relationship entity.

##Adding Relatinoships
You add relationships to entities using the entities endpoint. It does not matter which entity you start with. You can add a wife:relationship to Fred from Wilma, or a husband:relationship from Wilma to Fred.

##Multiple Relationships
All relationships are stored many-many (even if conceptually there are one-one or one-many).