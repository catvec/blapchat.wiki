# Technical Overview
This page briefly describes the important concepts necessary to understand the BlapChat platform design.

# Table Of Contents
- [Design](#design)
- [Event System](#event-system)

# Systems
The BlapChat platform is comprised of a server and app system. 

#### Server System
Manages and stores data. Receives and sends events from / to app. Written in Go. 

#### App System
Displays and modifies data. Sends and receives events to / from the server. Android app written in Java.

These two systems communicate with events.

#### Events
A message system with a specific API actions. Specified by a resource and action data fields.  

The server and app communicate via Firebase Cloud Messaging (FCM) and HTTP. 

Events are not symmetric between the server and app, they send and receive different events. 