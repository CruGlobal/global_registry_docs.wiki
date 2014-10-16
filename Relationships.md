## Overview

Entities can be related to other entities using relationships. Simple parent-child entities can be modeled using child entities (like person <--> email_address). But if the related entity is a root entity (like person-person or person-ministry) a relationship should be used.

## Example API Calls

There is no endpoint for Relationships. Rather, Relationships are expressed as attributes of [[Entities]] and are manipulated with that endpoint.

* [[Create New Relationship]]