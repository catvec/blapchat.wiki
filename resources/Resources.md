# Table Of Contents
- [Resources](#resources)
    - [Data Schema](#data-schema)
    - [Actions](#actions)
    - [Caching](#caching)
- [Defined Resource](#defined-resources)
- [Action Behavior](#action-behavior)
    - [Create](#create)
    - [Get](#get)
    - [Update](#update)
    - [Delete](#delete)

# Resources
A resource is an abstract concept made up by the BlapChat API. There are many
different resource types (ex., user, picture, ect...). Each type has a data
schema. And provides a set of actions.

A resource is defined by its struct and the interfaces implements.

## Data Schema
A resource's data schema is defined by its Golang struct's format. It defines the
structure of the information a resource will hold.

The data schema will be used during resource data storage. And server <-> client
communication.

Storage is the process of persisting a resource's data in a database for later
use. The data schema will be used to generate a resource's database table schema.

A resource's data schema is also used by both the client and server to agree on
a common transport format.

Certain resources have private fields which they would like to store, but not
communicate to the client(ex., User.PasswordHash). In these cases the `json:"-"`
tag should be added to the struct field. To mark it as private.

## Actions
Resources provide actions which API clients can call. There are 4 valid actions:
create, get, update, delete. See the [[Actions]] page for more information.

Resources don't have to provide all or any of these actions. Resources provide
actions by implementing the Go interfaces: Creator, Getter, Updater, and
Deleter.

## Caching
The BlapChat platform implements [ETag caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/ETag).
An ETag is a hash that represents a resource's current data state. When the
resource's data changes, the ETag changes.

### Behavior
When making requests the client must provide the ETag value for the most recent
version of the resource they have stored locally. If no ETag is provided the
client is assumed to not have the resource.

The specifics of how ETag values are provided differs based on the action being
called (See [Implementation Sub-Section](#implementation)).

If the client provided ETag is the most recent ETag for the resource, no data is
returned. If the ETag is not the most recent ETag the newest version of
the resource is returned.

### Implementation
Certain actions require certain ETag caching related values. Without these
values the API will not respond successfully.

#### Caching - Create
The create action requires no caching related values.

#### Caching - Get
The get action requires a "If None Match" field.

For XMPP communication this value will be passed in the payload data via the key
`if_none_match`.

For HTTP communication this value will be passed in the `If-None-Match` header.

#### Caching - Update
The update action requires a "If Match" field.

For XMPP communication this value will be passed in the payload data via the key
`if_match`.

For HTTP communication this value will be passed in the `If-Match` header.

#### Caching - Delete
The delete action requires no caching related values.

# Defined Resources
The BlapChat API provides the following resources:

- [[User|Resource User]]
- [[Auth Token|Resource Auth Token]]
- [[Picture|Resource Picture]]
- [[Direct Message|Resource Direct Message]]


