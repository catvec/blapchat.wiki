# Technical Overview
This page briefly describes the important concepts necessary to understand the BlapChat platform design.

# Table Of Contents
- [The Platform](#the-platform)
- [Event Bus](#event-bus)
- [Server Design](#server-design)

# The Platform
The BlapChat platform is provided by a server and app system. The server will be written in Go. The app will only support Android.  

The server and app will communicate over a stateless message system.

# Event Bus
Firebase Cloud Messaging (FCM) will be used as an event bus. The server and app will both have a unique set of events they can send and receive.

Events will have an action and a resource. The server and app will send and receive specific events to operate the platform.

# Server Design
The server will provide an API which drives the core functionality of the BlapChat platform. It will manage pictures uploaded by users, and who has access to them. It will also provide additional features, such as chat.

Json Web Tokens (JWTs) will be used for stateless authentication along with PostgreSQL.