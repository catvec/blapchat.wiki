# Server Events
The server can receive events for the following resources: 

- [[User|User Server Events]]
- [[Auth Token|Auth Token Server Events]]
- [[Picture|Picture Server Events]]
- [[User Picture Share|User Picture Share Server Events]]

# Authentication
The server expects any events received to come with a `auth_token` payload data
field. This must be a valid JWT auth token with the following required claims:

- Issuer (`iss`): Who provided the token
    -
- Subject (`sub`): Who the token refers to
- Audience (`aud`): Who the token should be received by
- Not Before (`nbf`): When token starts being valid
- Issued At (`iat`): When the token was issued
- JWT ID (`jti`): The unique id of the token, for revocation

