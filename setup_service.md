# UI:
The UI can start at `start_menu`, `install_menu` or `services_handler`.
```mermaid
flowchart TD
    %% --------- Definition ---------
    start_menu[Start  Menu]
    install_menu[Install Menu]
    product_editor_menu>Product Editor]
    %%layout_editor_menu
    installer{install}
    services_handler_menu[Services Handler]

    %% --------- Codes ---------
    start_menu -. not_created .-> start_menu
    install_menu -. created .-> install_menu
    services_handler_menu -. installed .-> services_handler_menu

    %% --------- Relations ---------
    start_menu -- begin --> install_menu

    install_menu --> installer
    install_menu --> product_editor_menu --> install_menu
    %%install_menu --> layout_editor_menu --> install_menu

    installer -- success --> services_handler_menu
    installer -- failure --> install_menu

    services_handler_menu -- start --> services_handler_menu
    services_handler_menu -- stop --> services_handler_menu
    services_handler_menu -- uninstall --> start_menu
```

# API:
## Status:
### `GET` `/api/v1/status`
Return the current status of the project.

The `state`s are:
- `not_created`: The project is not installed nor created.
- `created`: The project is created but not installed.
- `installed`: The project is created and installed.

```json
"installed"
```

### `POST` `/api/v1/create`
Creates the project. It can only be called if the project is not created.

### `POST` `/api/v1/install`
Installs the project. Creates the database. It can only be called if the project is created.

### `POST` `/api/v1/uninstall`
Uninstalls the project:
- Stops all the microservices.
- Deletes the database.
- Deletes the project.

## Installation:
### **NOT IMPLEMENTED** `PATCH` `/api/v1/create/script`
Updates the script for the db.

## Microservices:
### `GET` `/api/v1/microservices`
Creates a stream of messages detailing the state of all microservices.

```json
{
    "id": "id",
    "name": "eatup_db",
    "state": "Running",
    "ip": "172.17.0.4",
    "port": "",
}
```
```json
{
    "id": "id",
    "name": "eatup_server",
    "state": "NotFound",
    "ip": null,
    "port": null,
}
```

###  `POST` `/api/v1/microservices/stop/:microservice_name`
Stops the specified microservice.

If it is already stopped or doesn't exist, does nothing.

### `POST` `/api/v1/microservices/start/:microservice_name`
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

