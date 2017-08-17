# User Picture Share Server Events
This page describes the server events available for the user picture share model.

# Table Of Contents
- [user_picture_share.list](#user_picture_sharelist)
- [user_picture_share.get](#user_picture_shareget)
- [user_picture_share.create](#user_picture_sharecreate)
- [user_picture_share.view](#user_picture_shareview)

# user_picture_share.list
List user picture shares for a user.

#### Request
- user_id (Integer): Id of user to find user picture shares for

#### Response
- user_picture_shares([]UserPictureShare): Array of user picture shares user has

# user_picture_share.get
Get specific user picture share.

#### Request
- id (Integer): Id of user picture share to retrieve

#### Response
- user_picture_share (UserPictureShare): User picture share that was specified

# user_picture_share.create
Create a user picture share.

#### Request
- picture_id (Integer): Id of picture to share
- picture_viewer_user_id (Integer): Id of user to share picture with
- length (Integer): How long user can view picture, give `-1` if infinite view time is desired
- shared_at (DateTime): Time picture was shared at. Any time after picture was created is accepted

#### Response
- user_picture_share (UserPictureShare): User picture share saved to database

# user_picture_share.view
Set the view_at field on a user picture share to now.

#### Request
- user_picture_share_id (Integer): Id of user picture share to mark as viewed
- viewed_at (DateTime): Date and time picture was viewed. Any time after user picture share .shared_at is accepted

#### Response
- user_picture_share (UserPictureShare): User picture share with updated viewed_at time