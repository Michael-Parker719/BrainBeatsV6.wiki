# Arduino Device
## Current Issues
EEG device has some noise that needs to be cleaned from the signal. <br>

## Explanation of Device/Build Documentation
MICHAEL TYPE STUFF HERE

***

## Libraries
Arduino Uploader Library: https://github.com/dbuezas/arduino-web-uploader <br>
Web Serial Port Library: https://github.com/WICG/serial <br>

The Arduino Uno R3 is connected to the web app using the ArduinoDeviceHandler.tsx module. The following section will explain the functions and properties within. <br>

## Properties
`hex_file_path:string`
> the hex file path on the site. EX: `/HEXFILENAME.ino.hex`. It MUST be defined before calling `uploadToArduino`. This hex file is obtained by EXPLANATION. <br>

`buffer:number[]`
> the buffer for the EEGProcessor. Size of `buffer_size`. <br>

`buffer_size:int`
> the amount of numbers to take before sending the `buffer` to EEGProcessor. Note: A higher number means a slower FFT runtime. <br>

`eegProcessor:EEGProcessor()`
> Processes the EEG data received from the `buffer`. Returns an array of post FFT numbers. Explained further in LINK <br>

## Functions
`void setHexFilePath(file: string)`
> set the path of the hex file to be uploaded to the device <br>

`bool uploadToArduino()`
> upload a hex file to the Arduino Board. Has some optional parameters from the Arduino Uploader Library (Libraries section). `OnProgress` simply returns a percentage done for debugging purposes. <br>

`DataStream5Waves listen()`
> listens to the serial port associated to the Arduino device via the Serial Port Library. `filter` is set to the Uno R3 vendor ID and the port baudRate is set to an estimated maximum for the arduino (9600). <br>

`void disconnect()`
> closes the port for the arduino device and stops all listening activity. <br>

