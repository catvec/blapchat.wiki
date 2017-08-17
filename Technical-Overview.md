# Technical Overview
This page briefly describes the important concepts necessary to understand the BlapChat platform design.

# Table Of Contents
- [Design](#design)
- [Event System](#event-system)

# Design
The BlapChat platform is provided by a server and an app. Several data models provide a state. An event system allows these 2 components to communicate.

The server, written in Go, will manage and store these data models. The Android app will send events to retrieve, create, and modify data models to the server.

The server will also send events to the app to notify it of things such as a new message or picture.

# Event System
Firebase Cloud Messaging (FCM) will be used to send and receive messages between server and app. FCM allows for arbitrary Json data to be sent in messages. This feature will be used to encode the name of the event being send, and any necessary data.  

Each event is specified by a resource and an action. The server and app subscribe to different events.