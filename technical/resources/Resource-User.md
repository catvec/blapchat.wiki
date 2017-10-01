# Table Of Contents
- [User](#user)
- [Data](#data)

# User
User resource.

# Data
- id (Integer): Unique integer id
- first_name (String)
- last_name (String)
- username (String): Name on platform
- profile_picture_id (Integer): Picture to use as user profile picture
- password_hash (String): One way bcrypt hash of user's password
    - **private**
