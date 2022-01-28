# Azure IoT Hub and IoT Central configuation

Connecting DesktopDevX apps to Azure IoT Hub and IoT Central.

## DPS and IoT Central

[az iot central device compute-device-key](https://docs.microsoft.com/en-us/cli/azure/iot/central/device?view=azure-cli-latest#az-iot-central-device-compute-device-key)

```bash
az iot central device compute-device-key --pk {primaryKey} --device-id {deviceid}
```

### Required Parameters

--device-id -d

The device ID of the target device.You can find the device ID by, clicking on the Connect button on the Device Details page.

--pk --primary-key

The primary symmetric shared access key stored in base64 format.


## DPS and IoT Hub

[Symmetric key attestation](https://docs.microsoft.com/en-au/azure/iot-dps/concepts-symmetric-key-attestation?tabs=azure-cli)

The IoT extension for the Azure CLI provides the compute-device-key command for generating derived device keys. This command can be used from Windows-based, Linux systems, and macOS systems from PowerShell or a Bash shell.

* Replace the value of --key argument with the Primary Key from your enrollment group.
* Replace the value of --registration-id argument with your registration ID.

```bash
az iot dps compute-device-key --key <your_group_enrollment_key> --registration-id <your_device_name>
```
