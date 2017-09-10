# Server Events
The server can receive events for the following resources: 

- [[User|User Server Events]]
- [[Auth Token|Auth Token Server Events]]
- [[Picture|Picture Server Events]]
- [[User Picture Share|User Picture Share Server Events]]

# Authentication
The server expects any events received to come with a `auth_token` data field. This must be a valid JWT auth token.