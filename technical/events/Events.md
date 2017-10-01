# Table Of Contents
- [Events](#events)
- [Target](#target)
- [Payload](#payload)

# Events
Events are the base of how the app and server communicate. They are used to
invoke actions which resources implement.

Events have a target and a payload. Both the server and app can send and
receive events.

# Target
The target portion of an event specifies which action to call, on which resource.

Event targets are interpreted with the sender and receiver in mind. The
same target sent from server to client has a different meaning if sent from
client to server.

A target provides the following information for use in determining which action
to call on a resource:

- Target resource
- Target [[action|Actions]]
- Target API version

The action field designates which action to invoke. And the resource field
designates which resource to invoke the action on. For more information on
actions see the [[Actions]] page.

The version field specifies the API version to contact. This should be a
[semantic version](http://semver.org/). If no version is provided, the most
recent version is assumed.

## Structure
Target data is stored in a struct with the following format:

- resource (String): Name of target resource
- action (String): Name of target [[action|Actions]]
- version (String): API SemVer formatted version to contact

# Payload
Events contain a payload section which holds data related to the event. The
format of this data changes depending on the event target.
