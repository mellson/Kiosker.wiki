Kiosker can send information about nearby bluetooth devices to JavaScript.

For this to work you have to implement a JavaScript function on your webpage with this signature

> `bluetoothSensorUpdate(bluetoothDevice, deviceId)`

`bluetoothDevice` is an object with a name and an address for the bluetooth device.
You can access the name with `bluetoothDevice.name` and the address with `bluetoothDevice.address`.

`deviceId` is a String with the id of the device calling the function.

You can start the bluetooth discovery by using the sensorBridge object injected into your javascript.
To get the sensorBridge object you need to have the setting `addSensorBridge` set to `true` in your settings.

To start the discovery call `sensorBridge.startBluetoothDiscovery()`
The discovery will automatically stop when finished.

### Example JavaScript Function
    function bluetoothSensorUpdate(bluetoothDevice, deviceId) {
        var bluetoothInfo = bluetoothDevice.name + " : " + bluetoothDevice.address;
    }

It is possible to get the list of paired bluetooth devices from Kiosker - `sensorBridge.getPairedDevices()`
This function returns a JSON array as a string, use the `JSON.parse()` to create an object from it.

### Example JavaScript Function
    function showPairedDevices() {
        document.getElementById("bluetoothDevicesId").innerHTML = "";
        var arr = JSON.parse(sensorBridge.getPairedDevices());
        var arrayLength = arr.length;
        for (var i = 0; i < arrayLength; i++) {
            document.getElementById("bluetoothDevicesId").innerHTML += "<li>" + arr[i] + "</li>";
        }
    }

You can see a demo webpage that uses the sensorBridge [here](https://github.com/mofus/KioskerWebDemo).