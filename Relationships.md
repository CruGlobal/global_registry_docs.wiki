## Overview

[[Entities]] can be related to other entities using Relationships. Simple parent-child Entities can be modeled using child Entities (like person <--> email_address). But if the related Entity is a root Entity (like person-person or person-ministry) a Relationship should be used.

## Example API Calls

There is no endpoint for Relationships. Rather, Relationships are expressed as attributes of [[Entities]] and are manipulated with that endpoint.

* [[Create Relationship]]
* [[Update Relationship]]