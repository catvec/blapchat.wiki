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
The concept of an event system is an abstract concept built on top of existing transport mechanisms. Each event is identified by a resource and action data field. The server and app both receive different events. 

Two transport mechanisms will be used: Firebase Cloud Messaging (FCM) and HTTP.

- The server can receive events from the app via FCM or HTTP. But can only send events to the app via FCM.
- The app can only receive events via FCM, and can send events to the server via both FCM and HTTP.