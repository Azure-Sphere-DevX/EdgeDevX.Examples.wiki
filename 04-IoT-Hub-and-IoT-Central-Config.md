# Azure IoT Hub and IoT Central configuation

Connecting DesktopDevX apps to Azure IoT Hub and IoT Central.

## Install the Azure CLI tools

Follow the [How to install the Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli) guide.

## DPS and IoT Central

[az iot central device compute-device-key](https://docs.microsoft.com/en-us/cli/azure/iot/central/device?view=azure-cli-latest#az-iot-central-device-compute-device-key)

```bash
az iot central device compute-device-key --pk {primaryKey} --device-id {deviceid}
```

## DPS and IoT Hub

You need to create Azure IoT Hub and Azure DPS services. Follow this [Quickstart: Set up the IoT Hub Device Provisioning Service with the Azure portal](https://docs.microsoft.com/en-us/azure/iot-dps/quick-setup-auto-provision).

### Create an enrollment group

1. Open the DPS blade from the Azure managemnt portal.
1. Select **Manage enrollments**.
1. Select **Add enrollment group**.
1. Name your group
1. Select [Symmetric Key](https://docs.microsoft.com/en-au/azure/iot-dps/concepts-symmetric-key-attestation?tabs=azure-cli) attestation type.
1. Select Save

### Create a device key

1. Open your newly created enrollment group.
1. Copy the primary public key to notepad.
1. Open a Terminal window on your computer and run the following command to generate a device derived key. Note, your device device name can be any arbitary/sensible name.

    ```bash
    az iot dps compute-device-key --key <your_group_enrollment_primaru_key> --registration-id <your_device_name>
    ```

[Symmetric key attestation](https://docs.microsoft.com/en-au/azure/iot-dps/concepts-symmetric-key-attestation?tabs=azure-cli)

The IoT extension for the Azure CLI provides the compute-device-key command for generating derived device keys. This command can be used from Windows-based, Linux systems, and macOS systems from PowerShell or a Bash shell with the [Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli) tools installed.

* Replace the value of --key argument with the Primary Key from your enrollment group.
* Replace the value of --registration-id argument with your registration ID.

```bash
az iot dps compute-device-key --key <your_group_enrollment_key> --registration-id <your_device_name>
```
