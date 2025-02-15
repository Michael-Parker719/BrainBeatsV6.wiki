# Arduino Device
## Explanation of Device/Build Documentation
ALEX TYPE STUFF HERE

***

## Code Explanation
### Libraries
Arduino Uploader Library: https://github.com/dbuezas/arduino-web-uploader <br>
Web Serial Port Library: https://github.com/WICG/serial <br>

The Arduino Uno R3 is connected to the web app using the ArduinoDeviceHandler.tsx module. The following section will explain the functions and properties within. <br>
### Properties
`hex_file_path`
> the hex file path on the site. EX: `/HEXFILENAME.ino.hex` This hex file is obtained by EXPLANATION. <br>

`buffer`
> the buffer for the EEGProcessor. Size of `buffer_size`. <br>

`buffer_size`
> the amount of numbers to take before sending the `buffer` to EEGProcessor. Note: A higher number means a slower FFT runtime. <br>

`eegProcessor`
> Processes the EEG data received from the `buffer`. Returns an array of post FFT numbers. Explained further in LINK <br>

### Functions
`void setHexFilePath(file: string)`
> set the path of the hex file to be uploaded to the device <br>

`bool uploadToArduino()`
``