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