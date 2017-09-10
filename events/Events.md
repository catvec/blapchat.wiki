# Table Of Contents
- [Events](#events)

# Events
Events are the base of how the app and server communicate. They are used
to invoke resource actions.

Events have a target and a payload. Both the server and app can send and
receive events.

## Target
The target portion of an event specifies the type of an event, and its
purpose.

Event targets are interpreted with the sender and receiver in mind. The
same target sent from server to client has a different meaning if sent from
client to server.

A target contains 3 pieces of data: a resource, an action, and a version. The
action field designates which action to invoke. And the resource field
designates which resource to invoke the action on.

The version field specifies the API version to contact. This should be a
[semantic version](http://semver.org/). If no version is provided, the most
recent version is assumed.

## Payload
Events contain a payload section which holds data related to the event. The
format of this data changes depending on the event target.
