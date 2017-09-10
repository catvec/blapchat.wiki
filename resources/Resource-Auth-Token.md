# Auth Token
A Json Web Token used to authenticate with the API.

## Data
Object not stored in database, or returned as Json. Instead the following claims are base64 encoded into a JWT and returned as a string:

- sub (Integer): Id of user to which auth token refers