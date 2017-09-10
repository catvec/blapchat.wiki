# Direct Message Server Events
This page describes the server events available for the direct message model.

# Table Of Contents
- [direct_message.list](#direct_messagelist)
- [direct_message.get](#direct_messageget)
- [direct_message.create](#direct_messagecreate)
- [direct_message.view](#direct_messageview)

# direct_message.list
List direct messages for a user.

#### Request
- user_id (Integer): Id of user to find direct messages for

#### Response
- direct_messages([]DirectMessage): Array of direct messages user has

# direct_message.get
Get specific direct message.

#### Request
- id (Integer): Id of direct message to retrieve

#### Response
- direct_message (DirectMessage): Direct message that was specified

# direct_message.create
Create a direct message.

#### Request
- recipient_user_id (Integer): Id of user who is receiving message
- picture_id (Integer): Id of picture to share
    - If none then `NULL`
- text (String): Text content of message
    - If none then `NULL`
- length (Integer): How long user can view picture
    - Give `-1` if infinite view time is desired
- sent_at (DateTime): Date and time which message was sent.

#### Response
- direct_message (DirectMessage): User direct message saved to database

# direct_message.view
Set the view_at field on a direct message to now.

#### Request
- direct_message_id (Integer): Id of direct message to mark as viewed
- viewed_at (DateTime): Date and time picture was viewed. Any time after user picture share .sent_at is accepted

#### Response
- direct_message (DirectMessage): Direct message with updated viewed_at time