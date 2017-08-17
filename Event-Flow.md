# Event Flow
Events are sent to and from the server and app in a specific pattern. Many related events can be bundled together for maximum efficiency. 

# Table Of Contents
- [Overview](#overview)
- [Authentication](#authentication)
- [Send Picture](#send-picture)
- [Receive Picture](#receive-picture)

# Overview
The usage of the BlapChat platform is powered by a list of Event Flows that occur between the server and app. These event flows occur when a user attempts to complete a action offered by the app. 

#### [Authentication](#authentication)
When the user first starts using the app they will encounter the authentication event flow.

One of two things can occur:

- New user
   - If the user is new to the BlapChat platform they will register with the system
   - Providing a new username and password
- Existing user
    - If the user is a current user of the BlapChat platform they will login to the system
    - Providing an existing username and correct password

In both of these cases the newly logged in user receives their user model and a valid auth token. They should use this auth token for all future requests. 
