# UI:
The UI can start at `start_menu`, `install_menu` or `services_handler`.
```mermaid
flowchart TD
    start_menu
    install_menu
    product_editor_menu
    %%layout_editor_menu
    installer{install}
    services_handler

    start_menu -- begin --> install_menu

    install_menu --> installer
    install_menu --> product_editor_menu --> install_menu
    %%install_menu --> layout_editor_menu --> install_menu

    installer -- success --> services_handler
    installer -- failure --> install_menu

    services_handler -- start --> services_handler
    services_handler -- stop --> services_handler
    services_handler -- uninstall --> start_menu
```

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