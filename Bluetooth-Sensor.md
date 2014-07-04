Kiosker can send information about nearby bluetooth devices to JavaScript.

For this to work you have to implement a JavaScript function on your webpage with this signature

> `bluetoothSensorUpdate(bluetoothDevices, deviceId)`

`bluetoothDevices` is a string array with the names of the nearby devices.

`deviceId` is a String with the id of the device calling the function.

It is possible to set the interval between discovery scans in the JSON settings through the parameter `bluetoothDiscoveryInterval` which is an `int`.
The value is set in seconds, but keep in mind that bluetooth discovery is highly demanding on the hardware.
A discovery takes up quite a lot of power - so be careful when setting to fast update speeds.

Remember you need to provide a `title` of the pages that are to receive updates from the bluetooth sensor.
This `title` is provided in the `bluetoothSensorReceivers` array.
The title must match one of the sites from the `sites` array.

### Example JavaScript Function
    function bluetoothSensorUpdate(bluetoothDevices, deviceId) {
        document.getElementById("bluetoothDevicesId").innerHTML = "";
        var arrayLength = bluetoothDevices.length;
        for (var i = 0; i < arrayLength; i++) {
            document.getElementById("bluetoothDevicesId").innerHTML += "<li>" + bluetoothDevices[i] + "</li>";
        }
        document.getElementById("bluetoothUpdaterId").innerHTML = "updated by " + deviceId;
    }