# Table Of Contents
- [Resources](#resources)
    - [Data Schema](#data-schema)
    - [Actions](#actions)
- [Defined Resource](#defined-resources)
- [Action Behavior](#action-behavior)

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

