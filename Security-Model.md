## Security Model
Row level security is enforced in two ways:
* **Implicit**: Each Entity Type has a `data_visibility` value of `private`, `public`, or `shared_ownership`. The default is `public`.
  * `public`: Any system can see data created for this entity type by any other system. This default is great for sharing general ministry information across systems (like names and locations of ministries).
  * `private`: Data created for this entity type can only be seen by the system that created the data, or other systems explicitly granted access (see **Explicit** below).
  * `shared_ownership`: This level of privacy is most applicable to `person` data, although it can be used for other data types when it makes sense. `shared_ownership` means that data created for this entity type can be seen by other systems that have proved they also have their own data for that entity. Using `person` as an example, both the HR and the Donor system have data on John Doe. When they both push their data to GR (in a way that allows GR to detect that the records are [[linked|Entity Matching]]), each system can see data pushed for that person by the other system.

**Explicit**: System A can state that it trusts System B, granting System B read-only access to all of it’s data. This is called a [[Trust Relationship|Trust Relationships]].

A system can never change another system’s data regardless of which security level is in use.