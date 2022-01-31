# Azure IoT Hub and IoT Central configuation

Connecting DesktopDevX apps to Azure IoT Hub and IoT Central.

## Install the Azure CLI tools

Follow the [How to install the Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli) guide.


The IoT extension for the Azure CLI provides the compute-device-key command for generating derived device keys. This command can be used from Windows-based, Linux systems, and macOS systems from PowerShell or a Bash shell with the [Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli) tools installed.

## DPS and IoT Central

### Create an IoT Central application

Follow the [Create an IoT Central application](https://docs.microsoft.com/en-us/azure/iot-central/core/howto-create-iot-central-application) guide.

### Create an IoT Central enrollment group

1. Select **Administration** from the sidebar menu.
1. Select **Device connection**.
1. Select **+New** to create a new enrollment group.
1. Name your group.
1. Select **Shared access signature** attestation type.
1. Select **Save**

### Create a device key

1. Open a Terminal window on your computer and run the [compute-device-key](https://docs.microsoft.com/en-us/cli/azure/iot/central/device?view=azure-cli-latest#az-iot-central-device-compute-device-key) command to generate a device derived key. Notes.
    - You will likely be prompted to insrall the azure-iot extension. Select **Y**, and press <kbd>Enter</kbd>..
    - The primary key is the primary key generated your newly created enrollment group.
    - The device id name is any arbitary/sensible name.

    ```bash
    az iot central device compute-device-key --pk {primaryKey} --device-id {deviceid}
    ```

1. Copy the derived key somewhere safe as you'll need to configure the Visal Studio Code launcher.

## DPS and IoT Hub

You need to create Azure IoT Hub and Azure DPS services. Follow this [Quickstart: Set up the IoT Hub Device Provisioning Service with the Azure portal](https://docs.microsoft.com/en-us/azure/iot-dps/quick-setup-auto-provision).

### Create a DPS enrollment group

1. Open the DPS blade from the Azure managemnt portal.
1. Select **Manage enrollments**.
1. Select **Add enrollment group**.
1. Name your group.
1. Select [Symmetric Key](https://docs.microsoft.com/en-au/azure/iot-dps/concepts-symmetric-key-attestation?tabs=azure-cli) attestation type.
1. Select Save.

### Create a derived device key

1. Open your newly created enrollment group.
1. Copy the primary public key to notepad.
1. Open a Terminal window on your computer and run the following command to generate a device derived key. Notes:

    - You will likely be prompted to insrall the azure-iot extension. Select **Y**, and press <kbd>Enter</kbd>.
    - The primary key is the primary key generated your newly created enrollment group.
    - The device device id is any arbitary/sensible name.

    ```bash
    az iot dps compute-device-key --key <your_group_enrollment_primary_key> --registration-id <your_device_id>
    ```

1. Copy the derived key somewhere safe as you'll need to configure the Visal Studio Code launcher.

## Run the application from Visual Studio Code

### Configure Visual Studio Code launcher

You need to pass the Azure IoT DPS or IoT Central and derived device key to your application.

The following steps assume you have opened one of the DesktopDevX.Examples with Visual Studio Code.

1. Go to and open the .vscode/launch.json file in VS Code.
1. Update the [args] json property for the build configuration.
1. Add the following information.

    - Your DPS or IoT Central ID Scope.
    - Your device id.
    - Your derived device key.

    For example:

    "args": ["-s", "<YOUR_SCOPE_ID>", "-d", "<YOUR_DEVICE_ID>", "-k", "<YOUR_DERIVED_DEVICE_KEY>"],
1. Save the launch.json file
1. Press <kbd>F5</kbd> to compile and run the application.

## Run the application from the command line

The following is an example of running an IoT Hub/Central DesktopDevX application from the command line and appsing in the ID Scope, device id and device derived id.

```bash
./build/avnet_end_to_end -s "<YOUR_SCOPE_ID>" -d "<YOUR_DEVICE_ID>" -k "<YOUR_DERIVED_DEVICE_KEY>"
```
