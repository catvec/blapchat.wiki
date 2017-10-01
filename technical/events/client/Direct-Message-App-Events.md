# Direct Message App Events
This page describes the app events available for the direct message model.

# Table Of Contents
- [direct_message.new_share](#direct_messagenew_share)
- [direct_message.viewed](#direct_messageviewed)

# direct_message.new_share
App user has had new direct message sent to them.

#### Request
- picture (Picture): Picture included in message, `null` if not present
- direct_message (DirectMessage): Direct message sent to user

#### Response
- errors ([]): Empty errors array to signify success

# direct_message.viewed
Friend views app user's direct message. Occurs when direct message .viewed_at is set to not `NULL`.

#### Request
- direct_message (DirectMessage): Direct message with updated viewed_at time

#### Response
- errors ([]): Empty errors array to signify success