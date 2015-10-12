One of the primary features of Global Registry is its ability to detect and associate data from multiple systems that relates to the same entity. The most common use for this is sharing information about a `person`. When a system posts an entity to the [[Create Entity]] endpoint, Global Registry will attempt to match an existing record in the following ways (applied in order, once a match is found the other methods are skipped):

1. `client_integration_id` - Since `client_integration_id` is a required field, it is available for matching on every create request. Some systems don't store the id that GR returns and simply use the create endpoint to submit updates. If the system sending the request has previously sent a request with the same `client_integration_id` for the same `entity_type`, this match will succeed.

2. `linked_identities` - If you're posting a new record to GR and your system knows what the primary key for that entity in another system that also uses GR, you can included the other system's client_integration_id in your POST request. GR will use those `linked_identities` to look for an existing record before creating a new record. In addition to matching on client_integration_id, you can also match on any entity_type that has been defined as containing unique values (see [[Create New Entity Type]] for more information). You can pass multiple `linked_identities` (as many as you have available) as a list where the key is the permalink of the system and the value is a hash of fields and values you want to match on. Only one of the linked_identities need match (logical OR, not AND).

3. `authentication` - Implicitly matching on authentication. For example, matching a person entity having authentication object with name `relay_guid` and value `12345678-9012-3456-7890-123456789012`:

```
        "authentication": {
          "id": "12345678-0af5-11e5-a49b-12543788cf06",
          "relay_guid": "12345678-9012-3456-7890-123456789012",
          "parent_id": "12345678-5a14-11e4-bd45-12543788cf06"
        }
```

Example request:
```json
{
    "entity": {
        "person": {
            "first_name": "John",
            "last_name": "Doe",
            "gender": "Male",
            "client_integration_id": "123",
            "linked_identities": {
                "pshr": {"account_number": "0123456"},
                "siebel": {"client_integration_id": "3-feadf"}
            }
        }
    }
}
```
**OR**
```xml
<entity>
  <person>
    <first-name>John</first-name>
    <last-name>Doe</last-name>
    <gender>Male</gender>
    <client-integration-id>123</client-integration-id>
    <linked-identities>
      <pshr>
        <employee-id>0123456</employee-id>
      </pshr>
      <siebel>
        <client-integration-id>3-feadf</client-integration-id>
      </siebel>
    </linked-identities>
  </person>
</entity>

```
