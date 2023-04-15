# Use Manual:
In this manual, we will explain how to setup and use Eatup.

## Requirements
<!-- TODO -->
This section is still under construction.

## Application
Build the application in android studio and install it on your device.

## Server
With the use of Makefile, the installation process is very easy. Just run the following command in the root directory of the project:
```bash
make install
```

The script will prompt you for a few values. Just fill them and run:
```bash
make run
```

To stop the server, run:
```bash
make stop
```

If you want to uninstall it, run:
```bash
make uninstall
```

However, if you want to reset the database, run:
```bash
make reset_db
```
