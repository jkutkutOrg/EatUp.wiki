## Features:
- layout_editor
- product_editor
- services_handler
- install

# API:
## Microservices:
### `GET` `/microservices`
Returns the list of microservices.

```json
[
    {
        "name": "eatup_db",
        "state": "running",
        "requires": []
    },
    {
        "name": "eatup_server",
        "state": "not_found",
        "requires": [
            "eatup_db"
        ]
    }
    ...
]
```

### `POST` `/microservices/stop/:microservice_name`
Stops the specified microservice.

If it is already stopped or doesn't exist, does nothing.

### `POST` `/microservices/start/:microservice_name`
Starts the specified microservice.

If already running, does nothing.

If it doesn't exist, creates and starts it.


# API Legend:
### Microservice state:
|Value|meaning|
|---|---|
|`running`|The microservice is running.|
|`stopped`|The microservice is stopped.|
|`not_found`|The microservice doesn't exist|