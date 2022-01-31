# Getting started with Azure Sphere DevX and RemoteX examples

## Clone the DesktopDevX.Examples

For Windows users, you must clone the project into the WSL2 filesystem. Not the Windows filesystem.

1. Clone the repo

    ```bash
    git clone https://github.com/Azure-Sphere-DevX/DesktopDevX.Examples.git
    ```

1. Initialise and update the repo submodules

    ```bash
    cd DesktopDevX.Examples && git submodule update --init --recursive
   ```

## Samples

There are six examples in the DesktopDevX.Examples repo:

1. [avnet_end_to_end](https://github.com/Azure-Sphere-DevX/DesktopDevX.Examples/tree/main/avnet_end_to_end):
    - Demonstrates the use of the DesktopDevX library to publishing data, device twins and direct methods to Azure IoT Services.
1. [avnet_end_to_end_ext](https://github.com/Azure-Sphere-DevX/DesktopDevX.Examples/tree/main/avnet_end_to_end_ext):
    - Demonstrates the use of the DesktopDevX library in conjunction with the RemoteX library to publishing data, device twins and direct methods to Azure IoT Services.
    - This example uses the RemoteX library to interaction with an Avnet Azure Sphere device across your network to read sensor data.
    - Update the RemoteX.cmake file with the IP address of your Azure Sphere.
1. [device_twins](https://github.com/Azure-Sphere-DevX/DesktopDevX.Examples/tree/main/device_twins):
    - Simple example demonstarting the use of device twin bindings and binding functions to Azure IoT Services.
1. [direct_methods](https://github.com/Azure-Sphere-DevX/DesktopDevX.Examples/tree/main/direct_methods):
    - Simple example demonstarting the use of direct method bindings and binding functions with Azure IoT Services.
1. [environment_logger](https://github.com/Azure-Sphere-DevX/DesktopDevX.Examples/tree/main/environment_logger):
    - RemoteX example demonstrating Azure Sphere remote peripheral access to an 8x8 LED panel, reading sensr data from an Avent Azure Sphere dev board and logging data to mutable storage.
    - Update the RemoteX.cmake file with the IP address of your Azure Sphere.
1. [hello_world](https://github.com/Azure-Sphere-DevX/DesktopDevX.Examples/tree/main/hello_world):
    - Simple example of using the Azure Sphere RemoteX library. Update the RemoteX.cmake file with the IP address of your Azure Sphere.
1. [Altair 8800 Emulator](https://github.com/gloveboxes/Altair8800.Linux)
    - This is the DesktopDevX implementation of the [Cloud Enabled Altair 8800 on Azure Sphere](https://github.com/AzureSphereCloudEnabledAltair8800/AzureSphereAltair8800) project. The code base for the DesktopDevX version and the Azure Sphere Altair project is 99% the same.

## Getting started with the DesktopDevX examples

The following steps assumed you are going to run the **avnet_end_to_end** example from Visual Studio Code

1. Start Visual Studio Code
1. If you are using a Linux or macOS computer, then open the **avnet_end_to_end** folder in the DesktopDevX.Examples folder.
1. If you are a Windows user, then you cloned the repo into the WSL filesystem. Open the project with using the VS Code Remote WSL extension.
1. If you cloned the repo to a network connected Linux computer (including a Raspberry Pi), open the project using the VS Code Remote SSL extension.
1. Open the .vscode/launch.json file and update the **args** property with your IoT DPS or IoT Central config. See [IoT Hub and IoT Central configuration](https://github.com/Azure-Sphere-DevX/DesktopDevX.Examples/wiki/04-IoT-Hub-and-IoT-Central-config#run-the-application-from-visual-studio-code).
1. If you plan to extent this application to use AzureSphereRemoteX then refer to [Intro to Azure Sphere RemoteX](https://github.com/Azure-Sphere-DevX/DesktopDevX.Examples/wiki/02-Intro-to-Azure-Sphere-RemoteX).
1. Press <kbd>F1</kbd>, and select **CMake: Delete Cache and Reconfigure.
1. Press <kbd>Ctrl+F5</kbd> to start CMake build and run the project with the debugger.
1. Press <kbd>Shift+F5</kbd> to start CMake build and run the project without the debugger.

## Run the application from the command line

The following is an example of running an IoT Hub/Central DesktopDevX application from the command line and appsing in the ID Scope, device id and device derived id.

1. Compile the application.

    ```bash
    cd avnet_end_to_end && \
    mkdir -p build && \
    cmake -B build && \
    cmake --build build --config release --target all && \
    cd ..
    ```

    Note, you can optismise the cmake build process by pss in the **jobs** argument with a number that matches the number of CPU cores on your computer. The following example optimises cmake for an 8 core CPU.

    ```bash
    cd avnet_end_to_end && \
    mkdir -p build && \
    cmake -B build && \
    time cmake --build build --config release --target all -j 8 && \
    cd ..
    ```

1. Run the compiled application.

    See [IoT Hub and IoT Central configuration](https://github.com/Azure-Sphere-DevX/DesktopDevX.Examples/wiki/04-IoT-Hub-and-IoT-Central-config).

    ```bash
    ./build/avnet_end_to_end -s "<YOUR_SCOPE_ID>" -d "<YOUR_DEVICE_ID>" -k "<YOUR_DERIVED_DEVICE_KEY>"
    ```

## References

- [Installing the azure-iot-sdk-c on Linux](https://github.com/Azure/azure-iot-sdk-c/blob/master/doc/devbox_setup.md#linux)
- [Event loop programming](https://linuxjedi.co.uk/2020/04/28/event-loop-programming-a-different-way-of-thinking)
- [How to install UV on Linux](https://stackoverflow.com/questions/42175630/how-to-install-libuv-on-ubuntu)
