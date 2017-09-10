# Direct Message
A text only message from one user to another.

## Data
- id (Integer): Unique integer id
- sender_user_id (Integer): Id of user who sent message
- recipient_user_id (Integer): Id of user who is receiving message
- picture_id (Integer): Id of picture if attached
    - If none then `NULL`
- text (String): Text content of message
    - If none then `NULL`
- length (Integer): How long user can view picture
    - If view length is infinite then this field is set to `-1`
- sent_at (DateTime): Date and time which message was sent.
- viewed_at (DateTime): Date and time which picture was viewed by user
    - If not view yet this field is set to `NULL`

One of .picture_id or .text, or both, must be not `NULL`.