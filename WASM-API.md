# Low level WASM API

## Layout
Internally, the library will create 2 buffers when initialized. One for input values and one for output results, after the library finishes the calculations. The library reserves some space for its own use in both input and output buffers. As a result, if you want to write some input data into the input buffer, you should not write from the zero index, but ask the library for the pointer. The library provides a pointer that points you to the correct index in the buffer, from which you can start writing your data.

## Workflow
The workflow is simple - you input the raw input values, like speed, or position on X/Y/Z into predefined positions in the input buffer. Then call a synchronous function of the library that does the calculation, and finally read the result values from the output buffer.

