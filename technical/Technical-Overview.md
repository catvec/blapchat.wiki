# Page going away

# Technical Overview
This page briefly describes the important concepts necessary to understand the BlapChat platform design.

# Table Of Contents
- [Systems](#design)
    - [Server System](#server-system)
    - [App System](#app-system)
    - [Event System](#event-system)
- [Event Flows](#event-flows)

# Systems
The BlapChat platform is comprised of a server and app system. 

## Server System
Manages and stores data. Receives and sends events from / to app. Written in Go. 

## App System
Displays and modifies data. Sends and receives events to / from the server. Android app written in Java.

These two systems communicate with events.

## Events
A message system with a specific API actions. Specified by a resource and action data fields.  

The server and app communicate via Firebase Cloud Messaging (FCM) and HTTP. 

Events are not symmetric between the server and app, they send and receive different events.

# Event Flows
The available API events are determined by things called Event Flows. Event flows represent actions that users complete to interact with the platform. By keeping the developed events to those needed by event flows we can ensure extra work. 
