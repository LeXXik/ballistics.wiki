# Low level WASM API

## Layout
Internally, the library will create 2 buffers when initialized. One for input values and one for output results, after the library finishes the calculations. The library reserves some space for its own use in both input and output buffers. As a result, if you want to write some input data into the input buffer, you should not write from the zero index, but ask the library for the offset. The library provides an offset that points you to the correct index in the buffer, from which you can start writing your data.

## Workflow
The workflow is simple - you input the raw input values, like speed, or position on X/Y/Z into predefined positions in the input buffer. Then call a synchronous function of the library that does the calculation, and finally read the result values from the output buffer.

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

## Constants
### `INPUT_BUFFER_OFFSET: u8`
### `OUTPUT_BUFFER_OFFSET: u8`
- Public
- Exposes constants of index offsets for input and output buffers
## Methods

### `.getInputBufferPtr(): Float64Array`
- Public
- Returns a pointer to the internal input buffer
### `.getOutputBufferPtr(): Float64Array`
- Public
- Returns a pointer to the internal output buffer
### `.SolveQuadric(index1: u8 = 0, index2: u8 = 1): u8`
- Private
- Exposed mainly for tests. Normally you don't need to use it directly.
- Returns amount of root solutions in `a^2 + bx + c = 0`
- Gets input from input buffer. If solutions found, outputs to output buffer.

Input Buffer
| Index  | Value |
| ------------- | ------------- |
| 0 | a |
| 1 | b |
| 2 | c |

Output Buffer
| Index  | Value |
| ------------- | ------------- |
| index1 | solution 1 |
| index2 | solution 2 |

_Method allows to specify the indexes of the output buffer, where to output the result. Deafults to 0 and 1, if not provided._


### `.SolveCubic(): u8`
- Private
- Exposed mainly for tests. Normally you don't need to use it directly.
- Returns amount of root solutions in `ax^3 + b*x^2 + c*x + d`
- Gets input from input buffer. Any solutions found, outputs to output buffer.

Input Buffer
| Index  | Value |
| ------------- | ------------- |
| 0 | a |
| 1 | b |
| 2 | c |
| 3 | d |

Output Buffer
| Index  | Value |
| ------------- | ------------- |
| 0 | solution 1 |
| 1 | solution 2 |
| 2 | solution 3 |


### `.SolveQuartic(): u8`
- Private
- Exposed mainly for tests. Normally you don't need to use it directly.
- Returns amount of root solutions in `ax^4 + bx^3 + c*x^2 + d*x + e`
- Gets input from input buffer. Any solutions found, outputs to output buffer.

Input Buffer
| Index  | Value |
| ------------- | ------------- |
| 0 | a |
| 1 | b |
| 2 | c |
| 3 | d |
| 3 | e |

Output Buffer
| Index  | Value |
| ------------- | ------------- |
| 0 | solution 1 |
| 1 | solution 2 |
| 2 | solution 3 |
| 3 | solution 3 |


### `.range(): u8`
- Public
- Calculate the maximum range that a ballistic projectile can be fired on given speed and gravity.
- Returns 1 if range is larger than 0, otherwise returns 0
Input Buffer
| Index  | Value |
| ------------- | ------------- |
| 0 | projectile velocity |
| 1 | force of gravity, positive is down |
| 2 | distance above flat terrain |

Output Buffer
| Index  | Value |
| ------------- | ------------- |
| 0 | maximum range|


### `.solveArcStatic(): u8`
- Public
- Solve firing angles for a ballistic projectile with speed and gravity to hit a fixed position.
- Returns number of unique solutions found: 0, 1, or 2.

Input Buffer
| Index  | Value |
| ------------- | ------------- |
| 0 | X of a point that projectile will fire from |
| 1 | Y --"-- |
| 2 | Z --"-- |
| 3 | scalar speed of projectile |
| 4 | X of a point that projectile is trying to hit |
| 5 | Y --"-- |
| 6 | Z --"-- |
| 7 | force of gravity, positive down |


Output Buffer
| Index  | Value |
| ------------- | ------------- |
| 0 | X of firing solution (low angle) |
| 1 | Y --"-- |
| 2 | Z --"-- |
| 3 | X of firing solution (high angle) |
| 4 | Y --"-- |
| 5 | Z --"-- |
