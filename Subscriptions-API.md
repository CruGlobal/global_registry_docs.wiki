Whenever an entity is modified (updated or deleted), a simple message is published to any subscribers to the corresponding entity type who also have data for that entity.

Notification Messages
---------------------
The notification messages are very simple.  They look something like this:

    {
      action: "update"
      id: "a6c9dbe0-d554-11e3-914f-12725f8f377c",
      client_integration_id: "1074"
    }
This indicates entity a6c9dbe0-d554-11e3-914f-12725f8f377c has been modified in some way:
one or more of its descendant entities/fields has been created, deleted, and/or updated.
To learn the new state, the partner system should perform an API request.
(Note: The entity is guaranteed to be a root entity.)

Endpoints
---------
Partner systems will need to have an http or https endpoint that can receive notification messages.

Subscription
------------
To subscribe to modification notifications,
the `subscriptions` api should be called with the parameters described below.
The API supports POST messages using either x-www-form-urlencoded or json entities.

Global Registry will then send a 'confirmation' message to your endpoint.
You or your system must then visit the `SubscribeURL` contained in that confirmation message.

Unsubscription
--------------
...


Parameters
----------

parameter                       | description
--------------------------------|------------
 `subscription[entity_type_id]` | the id of the entity type that your system would like to receive notifications of
 `subscription[endpoint]`       | An http or https url that will receive notifications.


JSON example:

```json
{
  "subscription": {
    "entity_type_id":"...", 
    "endpoint":"..."
  }
}
```
Both parameters are required.
