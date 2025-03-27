# Arduino Device
## Current Issues
EEG device has some noise that needs to be cleaned from the signal. <br>

## Building the EEG Device
To build the V6 Arduino Uno EEG device you will need the following:
- Arduino Uno R3
- AD8232 Heart Monitor Chip
- 3 Piece Electrode Lead
- One set of OpenBCI Snap Electrode Caps
- A 3 piece electronics header
- A very small piece of wire
- A small breadboard
- Some jumper wires
- Soldering Iron
- Razor blade
- Velcro strap

The following image shows the modifications you will need to make to the heart monitor chip.
![image](https://github.com/user-attachments/assets/db1a372b-2b2d-45a7-af5f-1234c5bd24f6) <br>
I found it easiest to start by cutting the two labeled traces. To do this, take your razor blade to the traces on the front side of the chip and carefully dig at the trace to break the connection. You can test that you did this properly by following the traces and using a multimeter to check for continuity where they should connect. The next step is to short the two labeled places to be shorted. Be careful not to let any solder spread to other connections and make unwanted shorts. Next, take the small piece of wire and solder it to each labeled point as shown with the yellow line. The last step for this is to solder the 3 piece electronics header to the GND, 3.3V, and Output ports to be placed on the breadboard. Below is an image of the finished modifications. <br>
![IMG_8691 (2)](https://github.com/user-attachments/assets/45a68d9c-bd38-4ddb-a321-75499145ef7c)
![IMG_8692](https://github.com/user-attachments/assets/408dc0ab-e37a-4903-8d83-105032c7238d)



Next step is to connect the chip with the Arduino using the breadboard
![circuit_image](https://github.com/user-attachments/assets/d560b33f-bc8f-4581-8908-80a56a5f2d97)
 <br>
This image shows the full circuit using the arduino. The Arduino is plugged into your computer through the USB port.
The 3 piece electrode lead is then plugged into the auxiliary port of the heart monitor chip and the OpenBCI snap electrodes are placed on the end of the leads. Super glue small pieces of Velcro to the back of each of the electrodes so it can be placed onto the Velcro strap and tightly wrapped around the head.

The current design for this device accepts 2 channels of input and one ground. The universal ground (black electrode) must  be placed on FPZ. The other two reference electrodes can be placed on any of these recommended pairs
- FP1 and FP2 (Frontal Lobe)
- T3 and T4 (Temporal Lobe)
- O1 and O2(Occipital Lobe)
Highlighted below are these node locations:
![1020SystemArduinoEEG](https://github.com/user-attachments/assets/438619ac-72fd-411d-ac02-666290748a08)

More instructions on building this device can be found [here](https://www.instructables.com/Mind-Control-3-EEG-Monitor/)


***

## Libraries
Arduino Uploader Library: https://github.com/dbuezas/arduino-web-uploader <br>
Web Serial Port Library: https://github.com/WICG/serial <br>

The Arduino Uno R3 is connected to the web app using the ArduinoDeviceHandler.tsx module. The following section will explain the functions and properties within. <br>

## Properties
`hex_file_path:string`
> the hex file path on the site. EX: `/HEXFILENAME.ino.hex`. It MUST be defined before calling `uploadToArduino`. This hex file must be placed in the public folder on in the codebase. This hex file is obtained on the Arduino IDE. Open your code you would like to upload to the arduino and go to Sketch->Export Compiled Binary. This will create a folder called build. You will now go to build->arduino.avr.uno->YOUR_FILE_NAME.ino.hex. Copy that file into the public folder of the code base and remove the .ino tag and only keep the .hex tag.<br>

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

