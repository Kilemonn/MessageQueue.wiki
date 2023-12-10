# Using the MessageQueue

The MessageQueue is relatively flexible and depending on your needs will depend on how you utilise it. This page will explain some simple use cases and how you would go about interacting with the MessageQueue to achieve these types of behaviours.

## Understanding MessageQueue Configuration

The MessageQueue's configuration settings and environmental property settings can be seen by calling: `GET` - `https://<host-name>/settings`.

## Retrieving Enqueued Messages as needed

The most simple scenario to utilise the MessageQueue would be to enqueue events as they occur. And have another application constantly polling the MessageQueue to see if there are any new messages available.

Messages can be created via the `POST` - `https://<host-name>/queue/entry` API.

Knowing which subQueue your messages are created in, the application attempting to poll the application can calling `PUT` - `https://<host-name>/queue/next` providing parameters for the `subQueue` and `assignedTo` which will indicate which subQueue the next available and unassigned message should be retrieved from and if it exists who it should be `assigned` to.

This message is still available in the MessageQueue and can be retrieved by `uuid` (`https://<host-name>/queue/entry/{uuid}`) or other means `https://<host-name>/queue/owned`, `https://<host-name>/queue/all`.

Once the message has been processed properly the polling application can delete this message completely from the MessageQueue via `DELETE` - `https://<host-name>/queue/entry`. Or the message can be retained in the assigned state.

## Retrieving Owned Messages

Once found, maybe they need to be released/unassigned.
