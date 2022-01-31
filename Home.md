# Welcome to the DesktopDevX.Examples wiki!

This project is community maintained.

## Supported systems

DesktopDevX and [AzureSphereRemoteX](https://github.com/Azure-Sphere-DevX/DesktopDevX.Examples/wiki/03-Azure-Sphere-RemoteX) development is supported on the following systems:

1. Windows with Windows Subsystem for Linux (WSL2)
2. Linux desktop (tested on Ubuntu 20.04)
3. Apple macOS (tested on Intel and Apple Silicon Monterey 12.1)
4. Raspberry Pi (tested on Raspberry Pi OS 32-bit - Bullseye)

---

## Azure Sphere DevX Documentation

DesktopDevX is API compatible with the Azure Sphere DevX APIs. This means with DesktopDevX and AzureSphereRemoteX you can build Azure Sphere DevX high-level applications on your desktop and port to Azure Sphere. The main advantage is rapid application development.

The DesktopDevX supports the AzureSphereDevX Bindings as documented at [AzureSphereDevX Library wiki](https://github.com/Azure-Sphere-DevX/AzureSphereDevX.Examples/wiki)

---

## DesktopDevX goal and limitations

The goal of the DesktopDevX project is to provide a rapid Azure Sphere prototyping experience.

1. DesktopDevX is excellent at application interaction modelling, especially for cloud enabled devices.
1. The development cycle is fast as you don't need to deploy your application to Azure Sphere to develop and test.
1. The both the source code and application model are identical on the desktop and device when using AzureSphereDevX.
1. When used in conjunction with the Azure Sphere RemoteX client library enables remote access to Azure Sphere Hardware.
1. Application timing will be consistent for desktop and Azure Sphere versions as timing is driven by an event loop.
1. Azure IoT Hub and IoT Central using Device Provisioning Service (DPS) or a connection string.
1. Hardware definitions are supported.
1. Azure Sphere mutable is supported.
1. Did I mention the developer cycle is fast :)

There are some important considerations when using this project:

1. The available memory resources on an Azure Sphere device is considerably less that your desktop computer.
1. You need to think like an embedded developer especially when considering memory allocation.
1. Only a subset of POSIX APIs are available on Azure Sphere. Check the Azure Sphere SDK Sysroots to understand what is available and code accordingly.
1. Azure Sphere services such as deferred updates are not available for prototyping with this project
1. No support for intercore apps.
1. No IoT Plug and Play support (for now).
1. No memory tracking usage (for now).
