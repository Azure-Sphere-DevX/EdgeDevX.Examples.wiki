# Welcome to RemoteX for Azure Sphere on Linux and macOS

This project is experimental.

The Azure Sphere RemoteX and DesktopDevX libraries are supported on the following computers:

1. Windows with WSL ([Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install))
1. Linux desktop Intel/ARM. Tested on Ubuntu 20.04 and Raspberry Pi OS
1. macOS. Tested tested on Monterey

---

## Azure Sphere DevX Documentation

The DesktopDevX supports the AzureSphereDevX Bindings as documented at [AzureSphereDevX Library wiki](https://github.com/Azure-Sphere-DevX/AzureSphereDevX.Examples/wiki)

---

## DesktopDexV goal and limitations

The goal of the DesktopDevX project is to provide a rapid Azure Sphere prototyping experience.

1. DesktopDevX is excellent at application interaction modeling, especially for cloud enabled devices.
1. You need to think like an embedded developer especially when considering memory allocation.
1. The development cycle is fast as you don't need to deploy your application to Azure Sphere to develop and test.
1. The both the source code and application model are identical on the desktop and device when using AzureSphereDevX.
1. Application timing will be consistent for desktop and Azure Sphere versions as timing is driven by an event loop.
1. Hardware definitions are supported.
1. Azure Sphere mutable is supported.
1. Did I mention the developer cycle is fast :)

There are some important considerations when using this project:

1. The available memory resources on an Azure Sphere device is considerably less that your desktop computer.
1. Only a subset of POSIX APIs are available on Azure Sphere. Check the Azure Sphere SDK Sysroots to understand what is available and code accordingly.
1. Azure Sphere services such as deferred updates are not available for prototyping with this project
1. The sample uses the full azure-iot-sdk-c SDK. The full SDK supports features not available on Azure Sphere, so don't call any azure-iot-sdk-c APIs directly.
1. No support for intercore apps.
1. No IoT Plug and Play support (for now).
1. No memory tracking usage (for now).


---

## Getting started

The following outlines how to:

1. Set up required software to install on your.
1. Use the GitHub AzureSphereRemoteX.Examples template.
1. Configure the IoT Hub connection string for your device.

---

## Install the required software on your computer

The following dependencies are required:

1. [GCC](https://en.wikipedia.org/wiki/GNU_Compiler_Collection) on Linux, [CLang](https://en.wikipedia.org/wiki/Clang) on macOS.
1. Required libraries:
    - ssl, uuid
    - [The UV Event Loop library](http://docs.libuv.org/en/v1.x/index.html)
1. Visual Studio Code and required extensions

### Install on Linux

```bash
sudo apt-get install libuv1.dev unzip cmake build-essential gdb curl libcurl4-openssl-dev libssl-dev uuid-dev ca-certificates git
```

### Install on macOS (Intel and Apple Silicon)

Install the CLang toolchain

```zsh
xcode-select — install
```

Install Homebrew

```zsh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Install required libraries

```zsh
brew update
brew install --HEAD libuv
brew install openssl
brew install ossp-uuid
```

---

## Install Visual Studio Code

Navigate to the [Visual Studio Code download page](https://code.visualstudio.com/) and download and install Visual Studion Code.

### Install Visual Studio Code extensions

Install the following VS Code extensions:

1. [C/C++ Extension Pack](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools-extension-pack)
1. [CMake](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cmake-tools)
1. [CodeLLDB](https://marketplace.visualstudio.com/items?itemName=vadimcn.vscode-lldb)
1. [Peacock](https://marketplace.visualstudio.com/items?itemName=johnpapa.vscode-peacock)


---

## Clone the AzureSphereRemoteX.Examples repo

Clone the AzureSphereRemoteX.Examples repo to your desktop. **Important**, if using Windows WSL, you **MUST** clone the project into the WSL file system.

```bash
git clone --recurse-submodules https://github.com/Azure-Sphere-DevX/AzureSphereRemoteX.Examples
```

---

## Understanding the repo structure

There are two projects in the repo.

1. DevX. The DevX project demonstrates using the DevX library to build a cloud connected Azure Sphere high-level application. The DevX project is source code compatible with applications built using the [AzureSphereDevX](https://github.com/Azure-Sphere-DevX/AzureSphereDevX) library.
2. RemoteX. The RemoteX project is an ideal starting point for building standalone Azure Sphere high-level applications and device drivers.

### Getting started with the DevX example

1. Start VS Code
1. If you are using a Linux or macOS computer, then open the DevX folder in the AzureSphereRemoteX.Examples folder.
1. If you are a Windows user and you cloned the repo into the WSL filesystem, then open the project with using the VS Code Remote WSL extension.
1. If you cloned the repo to a network connected Linux computer (including a Raspberry Pi), open the project using the VS Code Remote SSL extension.
1. From VS Code, open the **config.cmake** file, and set the following:
    1. The Azure Sphere developer board your are using.
    1. The IP Address of your Azure Sphere device.
    1. The IoT Hub device connection string.
1. Press <kbd>F1</kbd>, and select **CMake: Delete Cache and Reconfigure.
1. Press <kbd>Ctrl+F5</kbd> to start CMake build and run the project with the debugger.
1. Press <kbd>Shift+F5</kbd> to start CMake build and run the project without the debugger.

### Getting started with the RemoteX example


For more information, refer to [Get started with CMake Tools on Linux](https://code.visualstudio.com/docs/cpp/cmake-linux).

---



---

## References

* [Installing the azure-iot-sdk-c on Linux](https://github.com/Azure/azure-iot-sdk-c/blob/master/doc/devbox_setup.md#linux)
* [Event loop programming](https://linuxjedi.co.uk/2020/04/28/event-loop-programming-a-different-way-of-thinking)
* [How to install UV on Linux](https://stackoverflow.com/questions/42175630/how-to-install-libuv-on-ubuntu)
