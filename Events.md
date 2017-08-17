# Events
Events will contain an action and a resource.

## Action
What the event will do.

Actions are limited to:

- GET
- POST
- PUT (Full update)
- PATCH (Partial update)
- DELETE

## Resource
The subject of the event which the action will be performed on. Valid resource values are dependent on whether the event is being sent to the server or the app.

- [[Server Resources]]