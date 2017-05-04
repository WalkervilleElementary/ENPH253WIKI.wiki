**Arduino Code Style**

Arduino Code is similar to C++ so consider giving the [C++ Code Style Guidelines](https://github.com/WalkervilleElementary/ENPH253WIKI/wiki/C---Google-Style) a read.

Arduino also have a [arduino specific guideline](https://www.arduino.cc/en/Reference/StyleGuide) (It is quite short).

# Additional information

Common practice is to put `setup()` and `loop()` before other function.

# Major Differences

## \#define

Instead of using `define` for constants, it is better to use the const keyword in the global scope, as you will have type safety. For example, `const int16_t MYCONSTANT = 9001`

## Variable Types

On AVR, the default size of an int is 16 bits, which can cause overflows if your code was written for PCs with 32 bit integers in mind. In order to avoid confusion, instead use sized integer types, such as uint8_t, int32_t, etc. available after including <stdint.h>. 

The Arduino libraries do not use sized types, so here is what they convert to:

| type | x86_64 bit size | AVR bit size | min value | max value |
|------|-------------------|------------------|-----------|-----------|
| boolean | 8 | 8 | na | na |
| byte | 8 | 8 | 0 | 255 |
| char | 8 | 8 | -128 | 127 |
| unsigned int* | 32/64 | 16 | 0 | 65535 | 
| int | 32/64 | 16 | -32768 | 32767 |
| unsigned long | 64 | 32 | 0 | 4294967295 |
| long | 64 | 32 | -2147483648 | 2147483647 |
| float | 32 | 32 | -3.4028235E38 | 3.4028235E38 |

Avoid floating point types wherever possible. They are implemented in software on AVR, and very slow! If you need fractional parts of numbers, use fixed point arithmetic.

Avoid integer division by a non constant value in performance critical sections, as this can take hundreds of clock cycles. Dividing by a power of two on the other hand will compile to a bit shift, and dividing by a constant value to multiple bit shifts and additions.

