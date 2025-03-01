# Device Abstract Factory
This file exist in `root/frontend/src/util`. It was written mainly by version five with some modifications from version six. At first the class was used to generate placeholder data streams (or abstract) and was eventually changed to accommodate the real (or concrete) data streams. The comments will have some guidance in the code but this document is here to further explain some of the smaller details left out <br>

## Libraries
## Streams
These objects are how the data gets from the associated device to the web app and is then processed for the music algorithm. Version 5's devices/streams are the Ganglion, Cyton, and all testing/placeholder streams. Version 6's device/stream is the Arduino Uno R3 stream. <br>
## Stream Properties

## Stream Methods
`void constructor(settings: MusicSettings, debugOptionObject: TDebugOptionsObject, handler: any, enhancer: any)` <br>
The stream constructor method, used by the recording page to create and use a data stream.

`bool initializeConnection()` <br>
Connects the device to the web app. Usually involves some permissions.

`void recordInputStream()` <br>
Actively starts recording the input from the device and turning it into midi using the `handler` and `enhancer` parameters. 

`midi stopDevice()` <br>

`??? convertToBase64(file: Uint8Array)` <br>