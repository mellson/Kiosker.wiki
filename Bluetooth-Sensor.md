Kiosker can send information about nearby bluetooth devices to JavaScript.

For this to work you have to implement a JavaScript function on your webpage with this signature

> `bluetoothSensorUpdate(bluetoothDevices, deviceId)`

`bluetoothDevices` is a string array with the names of the nearby devices.

`deviceId` is a String with the id of the device calling the function.

You can start the bluetooth discovery by using the sensorBridge object injected into your javascript.
To get the sensorBridge object you need to have the setting `addSensorBridge` set to `true` in your settings.

To start the discovery call `sensorBridge.startBluetoothDiscovery()`
The discovery will automatically stop when finished.

It is possible to get the list of paired bluetooth devices from Kiosker - `sensorBridge.getPairedDevices()`
This function returns a JSON array as a string, use the `JSON.parse()` to create an object from it.

### Example JavaScript Function
    function bluetoothSensorUpdate(bluetoothDevices, deviceId) {
        document.getElementById("bluetoothDevicesId").innerHTML = "";
        var arrayLength = bluetoothDevices.length;
        for (var i = 0; i < arrayLength; i++) {
            document.getElementById("bluetoothDevicesId").innerHTML += "<li>" + bluetoothDevices[i] + "</li>";
        }
        document.getElementById("bluetoothUpdaterId").innerHTML = "updated by " + deviceId;
    }