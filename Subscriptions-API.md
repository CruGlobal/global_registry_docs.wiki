Whenever an entity is modified (updated or deleted), a simple message is `POST`ed to any subscribers to the corresponding entity type who also have data for that entity.

## Notification Messages
The notification messages are very simple.  They look something like this:

```json
{
  "action": "updated",
  "id": "a6c9dbe0-d554-11e3-914f-12725f8f377c",
  "client_integration_id": "1074",
  "triggered_by": "pshr",
  "entity_type": "person"
}
```
**OR**
```xml
<hash>
  <action>updated</action>
  <id>a6c9dbe0-d554-11e3-914f-12725f8f377c</id>
  <client-integration-id>1074</client-integration-id>
  <triggerd-by>pshr</triggerd-by>
  <entity-type>person</entity-type>
</hash>
```
This indicates entity `a6c9dbe0-d554-11e3-914f-12725f8f377c` has been modified in some way:
one or more of its descendant entities/fields has been created, deleted, and/or updated.
To learn the new state, the partner system should perform a `GET` request for that entity.
(Note: The entity is guaranteed to be a root entity.)

`triggered_by` is the permalink of the system making the change (or creating the new record). You can discover more about the triggering system via the [[Systems]] endpoint.

### Endpoints
Partner systems will need to have an http or https endpoint that can receive notification messages.

## Subscription
To subscribe to modification notifications,
send a `POST` to `/subscriptions` with the parameters described below.

Global Registry will then send a 'confirmation' message to your endpoint via a `POST` request.
You or your system must then send a `GET` request to the `subscribe_url` contained in that confirmation message. If your system does not visit the `subscribe_url` within 24 hours, your subscription will be deleted. Your endpoint must also respond to the confirmation message with a `200` response code or your subscription will be deleted. After the initial confirmation, Global Registry will use an exponential backoff pattern to continue to `POST` messages to your endpoint if it does not reply with a `200`. 

The message posted to your system will look like this:

```json
{
  "action": "confirm",
  "confirmation_url":"https://api.global-registry.org/subscriptions/8f0894f4-a49a-4548-941b-6c31bb9822f0/confirm"
}
```
**OR**
```xml
<hash>
  <action>confirm</action>
  <confirmation-url>https://api.global-registry.org/subscriptions/8f0894f4-a49a-4548-941b-6c31bb9822f0/confirm</confirmation-url>
</hash>
```

### Parameters

parameter         | required? | description
------------------|-----------|------------
 `entity_type_id` | **yes**   | The id of the entity type that your system would like to receive notifications of.
 `endpoint`       | **yes**   | An http or https url that will receive notifications.
 `format`         | no        | Format that you'd like notifications in. Options are `json` or `xml`. Default is `json`

#### JSON example:

```json
{
  "subscription": {
    "entity_type_id":"8f0894f4-a49a-4548-941b-6c31bb9822f0", 
    "endpoint":"https://example.com/updates"
  }
}
```

#### XML example:

```xml
<subscription>
  <entity-type-id>8f0894f4-a49a-4548-941b-6c31bb9822f0</entity-type-id>
  <endpoint>https://example.com/updates</endpoint>
  <format>xml</format>
</subscription>
```

## Unsubscription
`DELETE /subscriptions/{subscription_id}`

You can find out the id of a subscription by calling `GET /subscriptions`