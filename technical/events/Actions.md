# Table Of Contents
- [Actions](#action)
- [Action Behavior](#action-behavior)
    - [Create](#create)
    - [Get](#get)
    - [Update](#update)
    - [Delete](#delete)

# Actions
The BlapChat API provides functionality via actions which resources implement.
There are 4 actions which resources can implement: Create, Get, Update, and
Delete.

This specific verbage is a modified version of CRUD (Create Retrieve Update
Delete), meant to be more consistent with HTTP verbs.

Resources provide actions by implementing the Go interfaces: Creator, Getter,
Updater, and Deleter. See the

# Action Behavior
There are 4 allowed actions: create, get, update, delete. Each of these actions
has a defined behavior. Which is consistent independent of the resource that
implements it.

This allows for predictable API behavior.

## Create
The create action should make a new instance of a resource.

The data for the new resource should be passed in a field named `data`.

The newly created resource will be returned in the response via a field with the
name of the resource's type (ex., A created User would be returned in a `user`
field).

## Get
The get action should retrieve a resource.

It will return

#### No payload
If no payload data is provided the get action will return all available
resources for that resource type.

#### Id field
If the payload contains an `id` field, the action will filter resources by id to
match. If a resource with the specified id is found, it will be returned.
Otherwise a "not found" error will be returned.

#### Field filtering
Certain resources may also allow other fields to be provided via payload data to
filter resources by. However not all do, so refer to the resource documentation.

## Update
The update action should set a resource's values to those provided in the
payload data.

The id of the resource one wishes to update must be provided in an `id` field
of the payload.

Additionally a field named `data` must be provided. Which should contain the new
field values for the specified resource. Only the fields one wishes to set are
required.

## Delete
The delete action should delete the specified resource.

#### Id field
If the payload contains an `id` field, the action will delete the resource with
that id.

#### Field filtering
Certain resources may also allow other fields to be provided to designate which
resources to delete. These fields other than `id` are usually designed to delete
multiple of the same resource type. Based on a common factor.
