# Getting started with Azure Sphere DevX and RemoteX examples

## Clone the EdgeDevX.Examples

For Windows users, you must clone the project into the WSL2 filesystem. Not the Windows filesystem.

1. Clone the repo

    ```bash
    git clone https://github.com/Azure-Sphere-DevX/EdgeDevX.Examples.git
    ```

1. Initialize and update the repo submodules

    ```bash
    cd EdgeDevX.Examples && git submodule update --init --recursive
   ```

## Building samples on macOS and Linux

1. On macOS, build with the Clang compiler.
1. On Linux, build with the GCC compiler.

## Samples

There are six examples in the EdgeDevX.Examples repo:

1. [simple_publish](https://github.com/Azure-Sphere-DevX/EdgeDevX.Examples/tree/main/simple_publish):
    - Demonstrates simple publish message to Azure IoT Hub or IoT Central.
1. [avnet_end_to_end](https://github.com/Azure-Sphere-DevX/EdgeDevX.Examples/tree/main/avnet_end_to_end):
    - Demonstrates the use of the EdgeDevX library to publishing data, device twins and direct methods to Azure IoT Services.
1. [avnet_end_to_end_ext](https://github.com/Azure-Sphere-DevX/EdgeDevX.Examples/tree/main/avnet_end_to_end_ext):
    - Demonstrates the use of the EdgeDevX library in conjunction with the RemoteX library to publishing data, device twins and direct methods to Azure IoT Services.
    - This example uses the RemoteX library to interaction with an Avnet Azure Sphere device across your network to read sensor data.
    - Update the RemoteX.cmake file with the IP address of your Azure Sphere.
1. [device_twins](https://github.com/Azure-Sphere-DevX/EdgeDevX.Examples/tree/main/device_twins):
    - Simple example demonstarting the use of device twin bindings and binding functions to Azure IoT Services.
1. [direct_methods](https://github.com/Azure-Sphere-DevX/EdgeDevX.Examples/tree/main/direct_methods):
    - Simple example demonstarting the use of direct method bindings and binding functions with Azure IoT Services.
1. [environment_logger](https://github.com/Azure-Sphere-DevX/EdgeDevX.Examples/tree/main/environment_logger):
    - RemoteX example demonstrating Azure Sphere remote peripheral access to an 8x8 LED panel, reading sensr data from an Avent Azure Sphere dev board and logging data to mutable storage.
    - Update the RemoteX.cmake file with the IP address of your Azure Sphere.
1. [GPIO on Linux](https://github.com/Azure-Sphere-DevX/EdgeDevX.Examples/tree/main/gpio_on_linux):
    - Demostrates using GPIO on Linux.
1. [hello_world](https://github.com/Azure-Sphere-DevX/EdgeDevX.Examples/tree/main/hello_world):
    - Simple example of using the Azure Sphere RemoteX library. Update the RemoteX.cmake file with the IP address of your Azure Sphere.
1. [openai_functions](https://github.com/Azure-Sphere-DevX/EdgeDevX.Examples/tree/main/openai_functions):
    - Build a conversational intelligent edge device with OpenAI Functions.
1. [Altair 8800 Emulator](https://gloveboxes.github.io/altair_8800_docs)
    - This is the EdgeDevX implementation of the [Cloud Enabled Altair 8800 on Azure Sphere](https://gloveboxes.github.io/altair_8800_docs/) project. The code base for the EdgeDevX version and the Azure Sphere Altair project is 99% the same.

## Getting started with the EdgeDevX examples

The following steps assumed you are going to run the **avnet_end_to_end** example from Visual Studio Code

1. Start Visual Studio Code
1. If you are using a Linux or macOS computer, then open the **avnet_end_to_end** folder in the EdgeDevX.Examples folder.
1. If you are a Windows user, then you cloned the repo into the WSL filesystem. Open the project with using the VS Code Remote WSL extension.
1. If you cloned the repo to a network connected Linux computer (including a Raspberry Pi), open the project using the VS Code Remote SSL extension.
1. Open the .vscode/launch.json file and update the **args** property with your IoT DPS or IoT Central config.

    ```json
    "args": [ "-s", "ID_SCOPE", "-d", "DEVICE_ID", "-k", "DERIVED_DEVICE_KEY", "-n", "NETWORK_INTERFACE" ],
    ```

    The network interface is passed to the *dx_azureConnect(&dx_config, dx_config.network_interface, IOT_PLUG_AND_PLAY_MODEL_ID);* function in *InitPeripheralsAndHandlers* function.

    > The network interface argument is optional and declares the network interface with an active internet connection, for example, **eth0**, or **wlan0**. If the network interface is specified then an end to end network connectivity test to [www.msftconnecttest.com](http://www.msftconnecttest.com) is performed no more that once every 3 minutes. This is in line with the [Networking_GetInterfaceConnectionStatus](https://docs.microsoft.com/en-us/azure-sphere/reference/applibs-reference/applibs-networking/function-networking-getinterfaceconnectionstatus) function.

1. If you plan to extent this application to use AzureSphereRemoteX then refer to [Intro to Azure Sphere RemoteX](https://github.com/Azure-Sphere-DevX/EdgeDevX.Examples/wiki/02-Intro-to-Azure-Sphere-RemoteX).
1. Press <kbd>F1</kbd>, and select **CMake: Delete Cache and Reconfigure**.
1. Press <kbd>F5</kbd> to start CMake build and run the project with the debugger.
1. Press <kbd>Shift+F5</kbd> to start CMake build and run the project without the debugger.

## Run the application from the command line

The following is an example of running an IoT Hub/Central EdgeDevX application from the command line and appsing in the ID Scope, device id and device derived id.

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

    See [IoT Hub and IoT Central configuration](https://github.com/Azure-Sphere-DevX/EdgeDevX.Examples/wiki/04-IoT-Hub-and-IoT-Central-config).

    ```bash
    ./build/avnet_end_to_end -s "<YOUR_ID_SCOPE>" -d "<YOUR_DEVICE_ID>" -k "<YOUR_DERIVED_DEVICE_KEY>"
    ```

1. Specifying the network interface

    The network interface argument is optional and declares the network interface with an active internet connection, for example, **eth0**, or **wlan0**. If the network interface is specified then an end to end network connectivity test to http://www.msftconnecttest.com is performed no more that once every 3 minutes. This is in line with the [Networking_GetInterfaceConnectionStatus](https://docs.microsoft.com/en-us/azure-sphere/reference/applibs-reference/applibs-networking/function-networking-getinterfaceconnectionstatus) function.

    > The network interface is passed to the *dx_azureConnect(&dx_config, dx_config.network_interface, IOT_PLUG_AND_PLAY_MODEL_ID);* function in *InitPeripheralsAndHandlers* function. 

    The following example specifies **eth0** as the active internet connection.

    ```bash
    ./build/avnet_end_to_end -s "<YOUR_SCOPE_ID>" -d "<YOUR_DEVICE_ID>" -k "<YOUR_DERIVED_DEVICE_KEY>" -n "eth0"
    ```

## Network interface tools

You can list the network interfaces on your computer or linux device using the following tool. This will list all the network interfaces on the computer. Look for the adapter with a valid IP address. If you are using WSL then the network interface is **eth0**.

```bash
ifconfig
```

## References

- [Installing the azure-iot-sdk-c on Linux](https://github.com/Azure/azure-iot-sdk-c/blob/master/doc/devbox_setup.md#linux)
- [Event loop programming](https://linuxjedi.co.uk/2020/04/28/event-loop-programming-a-different-way-of-thinking)
- [How to install UV on Linux](https://stackoverflow.com/questions/42175630/how-to-install-libuv-on-ubuntu)
