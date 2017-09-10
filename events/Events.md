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

A target contains 2 pieces of data: a resource, and an action. Which specify the
action to invoke on a resource.

The receiver will inspect the target and determine if the specified resource
implements the requested action. If it does then the event will be passed to
the correct event handler. The return value of this event handler will then be
sent as a response to the original event.

## Payload


#####
# Events
This page describes the event system used for server <-> app communication.

# Table Of Contents
- [Event Model](#event-model)
- [Server And App Differences](#server-and-app-differences)

# Event Model
The entire event system operates around the concept of an **Event**.  

An event has a `resource` and `action` field, along with request data. The resource and action fields identify exactly what action the server or app should take when it receives an event. The request data provides necessary values for the specific operation.

When referring to events the `resource` `action` field combination is frequently written in the form: `resource.action` for brevity.

# Server And App Differences
The server and app systems both receive and send different events to each other. 

#### Server
The server can receive most events from either of the FCM or HTTP transports. However FCM is preferred for server to / from app communication. As it is more battery efficient for app devices.

> *Note: There are some events (labeled [HTTP Only]) which must be carried out via HTTP due to technical limitations*

#### App
The app can only receive events from the FCM transport. As such, the server can only communicate with the app directly via FCM. 

The app can send events via either of the FCM or HTTP transports. When possible FCM is used for battery efficiency. 
