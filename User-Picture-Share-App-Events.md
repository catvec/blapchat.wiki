# User Picture Share App Events
This page describes the app events available for the user picture share model.

# Table Of Contents
- [user_picture_share.new_share](#user_picture_sharenew_share)
- [user_picture_share.viewed](#user_picture_shareviewed)

# user_picture_share.new_share
App user has had new picture shared with them.

#### Request
- picture (Picture): Picture which was shared with user
- user_picture_share (UserPictureShare): User picture share containing share information

#### Response
- errors ([]): Empty errors array to signify success

# user_picture_share.viewed
Friend views app user's picture. Occurs when user picture share .viewed_at is set to not `NULL`.

#### Request
- user_picture_share (UserPictureShare): User picture share with updated viewed_at time

#### Response
- errors ([]): Empty errors array to signify success