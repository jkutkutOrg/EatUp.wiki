# Use Manual:
In this manual, we will guide you step-by-step to set up and use Eatup as efficiently as possible.

## Requirements
For an optimal setup and usage experience with Eatup, it's important that your system fulfills the following prerequisites:

1. **Docker**: Docker is crucial for setting up and running the Eatup backend. Please ensure that the latest version of Docker is installed on your system. Docker allows for the deployment of the application in a containerized environment, removing the need for managing individual software dependencies.

2. **Internet Connection**: An active internet connection is required to fetch the necessary resources, to push and pull updates, and for inter-container communication.

3. **Git**: Git is a version-control system used for tracking changes in source code during software development. You'll need Git installed to clone the Eatup repository to your local system.

4. **Java**: The Android application for Eatup is developed using Java. Make sure Java 16 or higher is installed on your system to compile and run the Android application.

## Application
1. Building and Installing: The Eatup Android application can be built and installed using Android Studio. With Android Studio and Java 17 installed on your system, open the Eatup application project. Once the project is loaded, select 'Build' > 'Make Project' from the menu to compile the application. Upon successful build, connect your Android device to your system. Ensure that 'USB Debugging' is enabled on your device. From the Android Studio device dropdown menu, select your connected device and hit 'Run' ('Shift + F10') to install the application on your device.

## Backend
The process of setting up the backend has been simplified using Docker and a Makefile. The steps to follow are detailed below:

1. Running the backend: Before running the backend, the script will prompt you for some values. Fill in the fields as prompted and run the following command to start the backend server:
```bash
make run
```
This command will start the Docker container of the backend and run it on the specified port.

2. Stopping the server: When you wish to stop the backend server, you can do so by running the following command:
```bash
make stop
```

This will halt the Docker container for the backend, thus freeing up the port it was utilizing.

We trust this user manual will guide you well in setting up and using Eatup. Should you encounter any difficulties or have further questions, please do not hesitate to contact us.