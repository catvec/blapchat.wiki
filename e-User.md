# User
User object.

## Data
- id (Integer): Unique integer id
- username (String): Name on platform
- password_hash (String): One way bcrypt hash of user's password
    - **private**

## Actions
### GET
Get user data.

#### Request
- lookup_by (String): Information field to find user by. Can be one of
    - `id`
    - `username`
- lookup_data (String): Data to find user with

#### Response
- user (User): User found by lookup

## POST
Create new user.

#### Request
- username (String): New username
- password (String): New password

#### Response
- user (User): New user object stored in database
- auth_token (String): Auth Token for new user

## PUT / PATCH
Update user.

#### Request
- username (String): New username
- password (String): New password

#### Response
- user (User): Updated user

## DELETE
Delete user.

#### Request
- user_id (Integer): Id of user to delete

#### Response
- errors (Object): Empty errors array to signify success