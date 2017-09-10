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

Resource's are defined by a struct and the interfaces it implements.

## Data Schema
A resource's data schema is the struct it is defined with. It defines the
structure of the information a resource will hold.

The data schema will be used for resource storage and server <-> client
communication.

Storage includes the process of persisting the data in a database
for later use.

Communication includes the sending and receiving of data between
server and client. The data schema will be used to establish a common format of
data that both the server and client agree on.

Certain resources have private fields which they would like to store, but not
communicate to the client(ex., User.PasswordHash). In these cases the `json:"-"`
tag should be added to the struct field. To mark it as private.

## Actions
Resources provide actions which API clients can call. There are 4 valid actions:
create, get, update, delete. This specific verbage is a modified version of CRUD
(Create Retrieve Update Delete), meant to be more consistent sounding.

Resources don't have to provide all or any of these actions. Resources provide
actions by implementing the Go interfaces: Creator, Getter, Updater, and
Deleter.

## Caching
The BlapChat platform employs caching via [ETag caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/ETag).
An ETag is a hash that represents a resource's current data state. When the
resource's data changes, the ETag changes.

### Behavior
When making requests the client must provide the ETag of the most recent version
of the resource they have locally. If no ETag is provided the client is assumed
to not have the resource.

If the client provided ETag is the most recent ETag for the resource no data is
returned. If the ETag is not the most recent ETag, or none is provide, the newer
version of the resource is provided.

### Implementation
Certain actions require certain ETag caching related values. Without these
values the API with not respond successfully.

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

# Action Behavior
There are 4 allowed actions: create, get, update, delete. Each of these actions
has a defined behavior. Which is consistent independent of the resource the
action is being called on.

This allows for predictable API behavior.

## Create
The create action should make a new instance of a resource.

The data for the new resource should be passed in a field named `data`.

## Get
The get action should retrieve a resource.

#### No payload
If no payload data is provided the get action will return all available
resources for that resource type.

#### Id field
If the payload contains an `id` field, the action will filter resources by id to
match. If a resource with the specified id is found, it will be returned.
Otherwise a not found error will be returned.

#### Field filtering
Certain resources may also allow other fields to be provided via payload data to
filter resources by. However not all do, so refer to the resource documentation.

## Update
The update action should set a resource's values to those provided in the
event payload data.

The id of the resource one wishes to update must be provided in the payload
data.

Additionally a field named `data` must be provided. Which should contain the new
field values for the specified resource. Only the fields one wishes to set are
required.

## Delete
The delete action should delete the specified resource.

#### Id field
If the payload contains an `id` field, the action will delete the resource with
that id.

#### Field filtering
Certain resources may also allow other fields to be provided to designate which
resources to delete. These fields other than `id` are usually designed to delete
multiple of the same resource type. Based on a common factor.
