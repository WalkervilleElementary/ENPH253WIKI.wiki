**Arduino Code Style**

Arduino Code is similar to C++ so consider giving the [C++ Code Style Guidelines](https://github.com/WalkervilleElementary/ENPH253WIKI/wiki/C---Google-Style) a read.

Arduino also have a [arduino specific guideline](https://www.arduino.cc/en/Reference/StyleGuide) (It is quite short).

# Additional information

Common practice is to put `setup()` and `loop()` before other function.

# Major Differences

## \#define

Instead of using `define` for constants, it is better to use `const int` or `const float`

## Variable Types

Be careful of overflow because variables are quite a bit smaller

| type | computer bit size | arduino bit size | min value | max value |
|------|-------------------|------------------|-----------|-----------|
| boolean | 8 | 8 | na | na |
| byte | 8 | 8 | 0 | 255 |
| char | 8 | 8 | -128 | 127 |
| unsigned int* | 32/64 | 16 | 0 | 65535 | 
| int | 32 / 64 | 16 | -32768 | 32767 |
| unsigned long | 64 | 32 | 0 | 4294967295 |
| long | 64 | 32 | -2147483648 | 2147483647 |
| float | 32 | 32 | -3.4028235E38 | 3.4028235E38 |

**Please avoid float if possible**
**unsigned long should be used to store the output of millis()**
**For unsigned int just use word**
**For unsigned char just use byte** 


