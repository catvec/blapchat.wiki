# User Picture Share
Record marking a user sharing a picture with another user

## Data
- id (Integer): Unique integer id
- picture_id (Integer): Id of picture
- picture_owner_user_id (Integer): Id of picture owner
- picture_viewer_user_id (Integer): Id of user who can view picture
- length (Integer): How long user can view picture
    - If view length is infinite then this field is set to `-1`
- shared_at (DateTime): Date and time which picture was shared
- viewed_at (DateTime): Date and time which picture was viewed by user
    - If not view yet this field is set to `NULL`