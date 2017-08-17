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