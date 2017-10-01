# User Server Events
The user resource implements the create, get, update, and delete actions.

# Table of contents
- [Create](#create)
- [Get](#get)
- [Update](#update)
- [Delete](#delete)

# Create
Create will instantiate a new user resource.

## Request
#### Data
All fields from the [[User data schema|Resource-User#data]] must be provided in
the event data payload.

With the exception of the `password_hash` field. Instead the raw password should
be provided in the `password_raw` field of the payload.

Because the new user password will be sent over plain text, this endpoint will
only work over an encrypted connection.

## Response
#### Data
The newly created user resource data will be returned in the `user` field.

####

# Get
Get user data.

#### Request
- lookup_by (String): Information field to find user by. Can be one of
    - `id`
    - `username`
- lookup_data (String): Data to find user with

#### Response
- user (User): User found by lookup

# user.create
Create new user.

#### Request
- username (String): New username
- password (String): New password

#### Response
- user (User): New user object stored in database
- auth_token (String): Auth Token for new user

# user.update
Update user.

#### Request
One or both of the following must be included:

- username (String): New username
- password (String): New password

#### Response
- user (User): Updated user

# user.delete
Delete user.

#### Request
- user_id (Integer): Id of user to delete

#### Response
- errors (Object): Empty errors array to signify success
