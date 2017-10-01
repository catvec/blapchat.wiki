# Auth Token Server Events
This page describes the server events available for the auth token model.

# Table Of Contents
- [auth_token.create](#auth_tokencreate)

# auth_token.create
Exchange user credentials for authentication token. 

#### Request
- username (String)
- password (String)

#### Response
- auth_token (String): JWT auth token