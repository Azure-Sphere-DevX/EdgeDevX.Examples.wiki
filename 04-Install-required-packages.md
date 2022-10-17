# Installing the required libraries and packages

The following list outlines the steps you'll need to complete. Be sure to follow the steps for your computer operating system.

1. Install Visual Studio Code.
1. Install the required libraries.

## Windows 10 and 11 users

Complete the following steps:

1. If you have not done so already, then install Windows Subsystem for Linux [(WSL2)](https://docs.microsoft.com/windows/wsl/install) and Ubuntu 20.04.
1. Optional, but recommended, install the [Windows Terminal](https://docs.microsoft.com/windows/terminal/install)

## Install the required packages

The Altair project requires the following packages:

1. [libuv](https://libuv.org/) event loop library.
1. SSL development library required for the Azure IoT SDK C.
1. [OSSP uuid](http://www.ossp.org/pkg/lib/uuid/) library required for the Azure IoT SDK C.
1. C compiler and debugging tools.

### Windows Subsystem for Linux users

Follow these steps to install the required packages.

1. Open an WSL Ubuntu Terminal window.
1. Run the following command to install the required packages

    ```bash
    sudo apt-get install -y libuv1-dev cmake build-essential gdb curl libcurl4-openssl-dev libssl-dev uuid-dev ca-certificates git clang libgpiod-dev gpiod
    ```

### Linux desktop users

Follow these steps to install the required packages.

1. Open a Terminal window.
1. Run the following command to install the required packages

    ```bash
    sudo apt-get install -y libuv1-dev cmake build-essential gdb curl libcurl4-openssl-dev libssl-dev uuid-dev ca-certificates git clang libgpiod-dev gpiod
    ```

### macOS users

1. Install Xcode command line tools

    ```bash
    xcode-select --install
    ```

    <!-- https://osxdaily.com/2014/02/12/install-command-line-tools-mac-os-x/ -->

1. Install [Homebrew](https://brew.sh/)

    ```bash
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
    ```

1. Open a Terminal window.
1. Run the following command to install the required packages.

    ```bash
    brew install libuv openssl ossp-uuid
    ```

### Raspberry Pi and Beaglebone users

1. From your desktop computer, start an SSH session to your Raspberry Pi.
1. From the SSH session, run the following command to install the required packages

    ```bash
    sudo apt-get install -y libuv1-dev cmake build-essential gdb curl libcurl4-openssl-dev libssl-dev uuid-dev ca-certificates git clang libgpiod-dev gpiod
    ```

## Install Visual Studio Code and extensions

1. Install [Visual Studio Code](https://code.visualstudio.com&azure-portal=true).
1. Install [CMake Tools](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cmake-tools)
1. Install [C/C++](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools)
1. Install the [Visual Studio Code CodeLLDB extension](https://marketplace.visualstudio.com/items?itemName=vadimcn.vscode-lldb)
1. Install the [Remote-WSL extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-wsl&azure-portal=true) if building solution with Windows Subsystem for Linux.
1. Install the [Remote-SSH extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh&azure-portal=true) if building solution on a remore Linux device including Raspberry Pi.
