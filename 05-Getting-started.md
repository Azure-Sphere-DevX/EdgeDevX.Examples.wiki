# Getting started with Azure Sphere DevX and RemoteX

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

## Getting started with the DevX example

1. Start VS Code
1. If you are using a Linux or macOS computer, then open the DevX folder in the AzureSphereRemoteX.Examples folder.
1. If you are a Windows user and you cloned the repo into the WSL filesystem, then open the project with using the VS Code Remote WSL extension.
1. If you cloned the repo to a network connected Linux computer (including a Raspberry Pi), open the project using the VS Code Remote SSL extension.
1. From VS Code, open the **RemoteX.cmake** file, and set the following:
    1. The Azure Sphere developer board your are using.
    1. The IP Address of your Azure Sphere device.
    1. The IoT Hub device connection string.
1. Press <kbd>F1</kbd>, and select **CMake: Delete Cache and Reconfigure.
1. Press <kbd>Ctrl+F5</kbd> to start CMake build and run the project with the debugger.
1. Press <kbd>Shift+F5</kbd> to start CMake build and run the project without the debugger.

### Getting started with the RemoteX example


For more information, refer to [Get started with CMake Tools on Linux](https://code.visualstudio.com/docs/cpp/cmake-linux).

---

## References

* [Installing the azure-iot-sdk-c on Linux](https://github.com/Azure/azure-iot-sdk-c/blob/master/doc/devbox_setup.md#linux)
* [Event loop programming](https://linuxjedi.co.uk/2020/04/28/event-loop-programming-a-different-way-of-thinking)
* [How to install UV on Linux](https://stackoverflow.com/questions/42175630/how-to-install-libuv-on-ubuntu)
