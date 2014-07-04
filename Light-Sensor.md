Kiosker can send updates from the light sensor to a loaded webpage.

For this to work you have to implement a JavaScript function on your webpage with this signature

> `lightSensorUpdate(lux, deviceId)`

`lux` is a float value ranging from 0.0 to 32768.0.
The value is in SI lux units (m/s^2).

`deviceId` is a String with the id of the device calling the function.

It is possible to set the update speed (or delay as it is also called) of the light sensor in the JSON settings by changing the `lightSensorDelay` option which is an `int`.
The possible values range from 0 (fastest) to 3 (normal).
These speeds follows the Android SensorManager delay speeds found [here](http://developer.android.com/reference/android/hardware/SensorManager.html).
Remember you need to provide a `title` of the pages that are to receive updates from the light sensor.
This `title` is provided in the `lightSensorReceivers` array.
The title must match one of the sites from the `sites` array.

### Example JavaScript function
    function lightSensorUpdate(lux, deviceId) {
          document.getElementById("lightsensorId").innerHTML = lux;
          document.getElementById("lightsensorUpdaterId").innerHTML = "updated by " + deviceId;
      }