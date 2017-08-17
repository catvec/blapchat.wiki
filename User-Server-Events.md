# User Server Events
This page describes the server events available for the user model.

# Table of contents
- [user.get](#userget)
- [user.create](#usercreate)
- [user.update](#userupdate)
- [user.delete](#userdelete)

# user.get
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