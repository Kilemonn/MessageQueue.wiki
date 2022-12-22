# MessageQueue

*`MessageQueue` and `MultiQueue` are used interchangeably and are both referring to the application.*

## Application Overview

The MessageQueue application provides a REST API to interact with multiple message queues via a single application. Each of these are "sub-queues" are separate from one another and within the code and REST API this is referred to as the "queue type" or "type".
You need to always specify the "type" when interacting with the application so that it understands what "sub-queue" you wish to interact with. There are some exceptions such as the UUID search which will search the whole MultiQueue.
The MultiQueue also allows messages to be "assigned" but not consumed (incase the processing application fails so that the message is not lost). The best way to explain this is probably with an example of the common payload used when interacting with the REST endpoints.

## Payload Overview

An example response payload returned when a `QueueMessage` is created:
```json
{
    "queueType": "test",
    "message": {
        "payload": {
            "property": "a test2",
            "id": 123,
            "is_ok": true
        },
        "type": "test",
        "assignedTo": null,
        "uuid": "2e24b00b-328f-4972-82e6-a0480ad823f8"
    }
}
```




