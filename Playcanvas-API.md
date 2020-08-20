# Playcanvas implementation

## Installation 
The Playcanvas implementation is compiled in IIFE mode, so all you need to do is simply download the contents of `dist/pc-ballistics` and place them anywhere in your project. The library will automatically start when your app starts, so you don't need to attach it anywhere. 

## Contents
The folder contains 2 files:
- `ballistics.min.js` - this is a Playcanvas implementation. It is served as a glue between the core library and Playcanvas systems.
- `ballistics.wasm` - this is a core library binary that does all the heavy lifting in calculating the trajectories.

## Quick Start
First, wait for the library to load, then use it. When the library is ready, it will fire an event `ballistics:ready`. As such, you can use it to make sure the library is ready, before you start shooting your projectiles :) Here is an example snippet of how you can do that:
```js
var Cannon = pc.createScript('Cannon');

Cannon.prototype.initialize = function () {
    // wait for the event from the library, or check the global space in case 
    // library was already loaded before this script
    if (!window.Ballistics)
        this.app.on('ballistics:ready', this.libReady, this);
    else
        this.libReady();
};

Cannon.prototype.libReady = function () {
    this.ready = true;
};

Cannon.prototype.fire = function () {
    if(!this.ready) return;
    
    // if we are here, then library is loaded and ready, we can use it
    var range = Ballistics.range(15, 0);
};
```


## Pointers
Before you write into input buffer, or read from output one, you should first get the buffer offset value from the library that will point you to the correct place in the buffer.
For this purpose the library exports two constants, one for each buffer:
```as
export const INPUT_BUFFER_OFFSET: u8;
export const OUTPUT_BUFFER_OFFSET: u8;
```
And here is how you can grab and use them from Javascript:
```js
// grab the pointers to input and output buffers
const inputPtr = ballistics.getInputBufferPtr();
const outputPtr = ballistics.getOutputBufferPtr();

// get the offsets from where we can read/write our data
const inputOffset = ballistics.INPUT_BUFFER_OFFSET.valueOf();
const outputOffset = ballistics.OUTPUT_BUFFER_OFFSET.valueOf();

// ask AssemblyScript loader to get array buffer views, so we can read/write into buffers
const input = __getArrayView(inputPtr);
const output = __getArrayView(outputPtr);

// now we can write data directly into buffers in WASM
let offset = inputOffset;
input[offset++] = 10;
input[offset++] = 4;
input[offset++] = 5;

// or read from
offset = outputOffset;
const a = output[offset++];
const b = output[offset++];
```
Once you are done with the buffers, you should ask AssemblyScript loader to release the pointers:
```js
__release(inputPtr);
__release(outputPtr);
```

# API
The zero indexes of input and output buffers below are assumed starting from `INPUT_BUFFER_OFFSET` and `OUTPUT_BUFFER_OFFSET`. In other words:
```js
0 == INPUT_BUFFER_OFFSET
1 == INPUT_BUFFER_OFFSET + 1
2 == INPUT_BUFFER_OFFSET + 2
// etc
```
All input and output values in buffers are of `64 bit float`. If you use Javascript, then it is a default type for `Number`, so you don't need to do any special type conversions.

Use sidebar on the right to navigate through API.