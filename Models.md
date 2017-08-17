# Models
Models defined for use in the BlapChat platform:

- [[User|Model User]]
- [[Auth Token|Model Auth Token]]
- [[Picture|Model Picture]]
- [[User Picture Share|Model User Picture Share]]

# Storage
The server will store data in a PostgreSQL database.

# Event System
Specific action behavior is defined for models in the event system. 

## Get
The get action is used to retrieve a specific model. Fields marked with **`private`** in the documentation will not be returned via the event system.

## Update
The update action is used to update a specific model. An update event does not have to contain every single model field. Instead it can only contain the field which is being updated.