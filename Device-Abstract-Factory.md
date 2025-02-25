# Device Abstract Factory
This file exist in `root/frontend/src/util`. It was written mainly by version five with some modifications from version six. At first the class was used to generate placeholder data streams (or abstract) and was eventually changed to accommodate the real (or concrete) data streams. The comments will have some guidance in the code but this document is here to further explain some of the smaller details left out <br>

## Libraries
## Streams
These objects are how the data gets from the associated device to the web app and is then processed for the music algorithm. Version 5's devices/streams are the Ganglion, Cyton, and all testing/placeholder streams. Version 6's device/stream is the Arduino Uno R3 stream. <br>
## Stream Properties

## Stream Methods
`void constructor(settings: MusicSettings, debugOptionObject: TDebugOptionsObject, handler: any, enhancer: any)` <br>

`bool initializeConnection()` <br>

`void recordInputStream()` <br>

`midi stopDevice()` <br>

`??? convertToBase64(file: Uint8Array)` <br>