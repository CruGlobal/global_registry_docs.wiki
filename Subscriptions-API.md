Entity Modification Subscriptions
---------------------------------

Global Registry uses Amazon SNS to publish entity modification notifications.
Whenever an entity is modified (created, updated, or deleted),
a simple message is published to an Amazon SNS topic corresponding to the entity's root type.
Partner systems can receive notifications by subscribing to the topics they are interested in.


Notification Messages
---------------------
The notification messages are very simple.  They look something like this:

    {
      id: 523046,
      type_id: 1074,
    }
This indicates entity 523046 (which is an instance of the entity type 1074) has been modified in some way:
it and/or one or more of its descendant entities/fields has created, deleted, and/or updated.
To learn the new state, the partner system should perform an API request.
(Note: The entity and entity type are both guaranteed to be roots.)

Actually, the above is slightly a lie:
it's possible (though rare) that a notification message will be published even when the entity has not been modified.
Subscribing systems should be aware of this.
(This comes from the fact that the SNS api is not transactional,
and even if it were rails doesn't support distributed transactions.)


Endpoints
---------
Partner systems will need to have an http or https endpoint that can receive notification messages.
See
[Amazon's HTTP/HTTPS Endpoint docs](http://docs.aws.amazon.com/sns/latest/dg/SendMessageToHttp.html)
for the HTTP format of the notification messages that SNS sends.
Note the CA requirements if the endpoint is https.
The "Message" attribute will contain the json notification message described above.
(TODO: will this be encoded into a string, or will this be a json object?)

It's also feasible that a partner system could subscribe an Amazon SQS queue as an endpoint.
The `subscriptions` api does not currently support this, but it might be easy enough to add if it's needed.

Subscription
------------
To subscribe to modification notifications,
the `subscriptions` api should be called with the parameters described below.
The API supports POST messages using either x-www-form-urlencoded or json entities.

Amazon will then send a 'confirmation' message to your endpoint.
You or your system must then visit the `SubscribeURL` contained in that confirmation message.
This is described in
[Step 1](http://docs.aws.amazon.com/sns/latest/dg/SendMessageToHttp.html#SendMessageToHttp.prepare)
of Amazon's HTTP/HTTPS Endpoint docs.

Unsubscription
--------------
To stop receiving modification notifications,
visit the `UnsubscribeURL` contained in the notification messages.


Parameters
----------

parameter                       | description
--------------------------------|------------
 `subscription[entity_type_id]` | the id of the entity type that your system would like to receive notifications of
 `subscription[endpoint]`       | An http or https url that will receive notifications.


Both parameters are required.
