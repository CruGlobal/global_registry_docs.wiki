# Entities
Entities and Entity Types are the most important concepts in the Global Registry. All data in the Global Registry is based on (or related to) an entity.

## Entity Type

<pre>
        <code style="font-size: large;">
person
├──client_integration_id
├──first_name
├──last_name
└──email_address
   ├──email
   ├──primary
   └──location
</code>
</pre>


Entity Types define the structure of an entity. All systems share the same definition of a person

For example, this simplified definition of a person shows the fields and child_entities that are contained within the definition of a person. Entity Types can be customized using the API, or via the UI ()on the EntityTypes page of this website). All entity types are available to all systems.

##Root Entity Types
Root entities are top level entities with no parent. Most of the time you will be interacting with the person and ministry root entities.

However, you can create new Root Entity Types to model anything in Global Registry.

## System Entity Types
Entity Types that begin with an underscore, are reserved for collecting "system entity types". These are:

* _enum_values contains entities that list the possible values for an enum field.
* _relationships contains relationship entities. When two entities are related together (eg a person has a ministry relationship to a team), and entity is automatically created to represent the entity itself. This allows additional data to be collected agains this entity. Relationship entities behave exactly like enitties - except that they are automatically created and stored in a special folder.

# Entity

<pre>
<code style="font-size: large;">
├──id: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
├──client_integration_id: 1234
├──first_name: "Joe"
├──last_name: Blogs
└──email_address
   ├──email: joe@bloggs.com
   ├──primary: true
   └──location: home
</code>
</pre>

Entities store the actual data/information about a specific object (eg a person or ministry). Each systems entity data is stored independently.

An entity can only contain fields and child entities that are defined in the entitiy_type (button they do not have to contain values for everything defined). Entities can be added/updated/deleted using the api.The json definition of the entity is defined by its corresponding entity type. You only need to pass in the values you have, or you would like to change - but it must be in the correct structure. (Tip: To determine the correct json format to post/put entities, make a GET request for a single entity (from a single system). You can always post back the response you get from the call)

## System Isolation
System isolation is an important concept, that allows you to keep your existing business rules intact. You remain in control of your own data at all times. You cannot overwrite other systems values, and they cannot overwrite yours. All entity values from different systems are help separately by Global Registry. Whilst the definition of an entity_type is shared by all systems, the values contained in the entities are individual to each system.

It is possible to view the values from other systems to get a complete view of the data stored in the Global Registry about a person. But you are the only person who can edit your own data. You can also subscribe to receive notifications when other people add values for entities that you are interested in. Your system will then determine how to respond to these updates.

## Everything is an Array
All values in Global Registry are capable of being arrays. Your system may provide multiple values for any field or child entity. But if you only have one value for a field/entity, it is not rendered as a JSON array. There are some field where it doesn't appear to make sense to allow multiple values (e.g. first_name). However, multiple systems might hold slightly different values (e.g. Jon, Jonathan, Johnny etc). The same entity will hold all values from all systems - and hence an array is required. You need to bear this in mind when parsing JSON responses, as property might be an array.

## Normalization
It is very important that you try to add your data to existing fields (even if this requires minor manipulation of the data). This is our only way of normalizing the data. For example, you may store Gender with a simple "M" or "F" (or a boolean?). Global Registry defines this field with an enum (Male/Female). Please convert your data to Male/Female as your are inputting it into Global Registry. This allows us to use that field to filter (for example "all staff women").

## entity_id and client_integration_id
All entities (both root and child) have an entity_id. Whilst recommend that you store this id in your system - as the best way of updating an entity is using the PUT endpoint (which requires entity_id). You should also provide your own "client_integration_id" - at least for root level entities. (for example your own UserId or AddressId). Client Integration Id must be unique.

## Authentication GUIDs
Where possible, please supply a guid from either TheKey or Relay - along with other those from other systems like Facebook. This helps us identify people from different systems as being the same person.

## Required/Restricted Fields
There are no required or restricted fields in Global Registry. Your systems can publish as little or as much information as your would like and any entity or entity type. However, please bear in mind the following principles:

The person entity_type contains 25 core profile properties (in addition to extra properties that other systems have added). We would like to populate the core profiles fields for all our staff (at least). This is an organisational goal, not a technical requirement.
The ministry entity defines the global structure of our organization. Each country will define their own internal structure. Please do not try to redefine the structure of our global organization or the internal structure of other countries. Instead you should seek to reconcile your data agains the existing structure.
The global registry is dumb. It is a data warehouse that can model any entity. But it does not understand the data it holds - like the difference between a person or ministry. There are no "special rules" for any entities or fields.