# Resources
A resource is an abstract concept made up by the BlapChat API. There are many different resource types (ex., user, picture, ect...). Each type has a data schema. And provides a set of actions.  

Resource's are defined by a struct and the interfaces it implements.

## Data Schema

A resource's data schema is the struct it is defined with. It defines the resource's data structure. This data will later be serialized and sent to clients. 

## Actions


Resources defined for use in the BlapChat platform:

- [[User|Resource User]]
- [[Auth Token|Resource Auth Token]]
- [[Picture|Resource Picture]]
- [[Direct Message|Resource Direct Message]]

# Storage
The server will store data in a PostgreSQL database.

# Event System
Specific action behavior is defined for models in the event system. 

## Get
The get action is used to retrieve a specific model. Fields marked with **`private`** in the documentation will not be returned via the event system.

## Update
The update action is used to update a specific model. An update event does not have to contain every single model field. Instead it can only contain the field which is being updated.