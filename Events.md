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