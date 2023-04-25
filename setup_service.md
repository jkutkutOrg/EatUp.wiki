## Features:
- layout_editor
- product_editor
- services_handler
- install

# API:
## Microservices:
### `GET` `/microservices`
Creates a stream of messages detailing the state of all microservices.

```json
{
    "name": "eatup_db",
    "state": "running",
    "requires": []
}
```
```json
{
    "name": "eatup_server",
    "state": "not_found",
    "requires": ["eatup_db"]
}
```

### **NOT IMPLEMENTED** `POST` `/microservices/stop/:microservice_name`
Stops the specified microservice.

If it is already stopped or doesn't exist, does nothing.

### **NOT IMPLEMENTED** `POST` `/microservices/start/:microservice_name`
Starts the specified microservice.

If already running, does nothing.

If it doesn't exist, creates and starts it.


# API Legend:
### Microservice state:
|Value|meaning|
|---|---|
|`created`|The microservice has been created, but not started.|
|`running`|The microservice is running.|
|`restarting`|The microservice is restarting.|
|`exited`|The microservice has exited.|
|`paused`|The microservice is paused.|
|`dead`|The microservice is dead.|

