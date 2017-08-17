# Event Flow
Events are sent to and from the server and app in a specific pattern. Many related events can be bundled together for maximum efficiency. 

# Table Of Contents
- [Overview](#overview)
- [Authentication](#authentication)
- [Send Picture](#send-picture)
- [Receive Picture](#receive-picture)

# Overview
The usage of the BlapChat platform is powered by a list of Event Flows that occur between the server and app. These event flows occur when a user attempts to complete a action offered by the app. 

- [Authentication](#authentication)
    - When the user first starts using the app they will encounter the authentication event flow
    - This flow provides new and current users with a valid JWT auth token for their account
- [Send Picture](#send-picture)
     - When a user takes and shares a picture with their friends
- [Receive Picture](#receive-picture)
     - When a user receives a picture shared with them by a friend

# Authentication
Provides users with credentials which the server can use to identify clients. 

When a client first contacts the BlapChat platform one of two things can occur:

- New user
   - If the user is new to the BlapChat platform they will register with the system
   - Providing a new username and password
- Existing user
    - If the user is a current user of the BlapChat platform they will login to the system
    - Providing an existing username and correct password

After both of these cases the newly logged in user receives their user model and a valid auth token. They should use this auth token to authenticate for all future requests. 

## Events
**New User**
```
| App |                 | Server |
 -----                   --------
 username=?     ->       user.create
 password=?
                <-       user=User
                         auth_token=String
```

**Existing User**
```
| App |                 | Server |
 -----                   --------
 username=?      ->      auth_token.create
 password=?
                 <-      auth_token=String
```

# Send Picture
Uploads a picture and shares it with friends.

First creates picture and uploads via HTTP only endpoint `picture.create`. Then creates user picture share models for each user the owner would like to share picture with.

## Events
```
| App |                                 | Server |
 -----                                   --------
Owner Sends Picture
====================
 auth_token=?                   ->      picture.create
 data=?
 text=?
 share_user_ids=?
                                <-      picture=Picture
                                        user_picture_shares=[]UserPictureShare
Friends View Picture
=====================
 user_picture_share.viewed      <-      user_picture_share=UserPictureShare
```

# Receive Picture
When a user receives a picture shared with them from one of their friends.

## Events
```
| App |                                 | Server |
 -----                                   --------
Receive Picture From Friend
============================
 user_picture_share.new_share     <-     picture=Picture
                                         user_picture_share
View Friends Picture
=====================
 user_picture_share_id=?          ->     user_picture_share.view
 view_at=?
```