# Welcome to the longBinaryStreamToHex wiki!

0. Purpose
1. Exit codes
2. Examples

***

## 0. Purpose
This application converts a (long) string of binary digits (encoded as ASCII characters) to an ASCII encoded hexadecimal string.
 
It was first intended as a helper program for working out an solution to a codegolf challenge. 

I decided though to make this a standalone program that is more useful than the initial one I had in mind. 

That is being capable of doing its job for more than just the one hardcoded binary string I was interested in to begin with.

***

## 1. Exit Codes
The exit codes of this program are negative numbers in the order that I thought of the assigned error condition. Alternatively the exit code denoting flawless operation is 0.

`-1`: The lenght of the binary string is not a multiple of 4 or 0. --> as Hexadecimal values are 4bits per digit this was the easiest to think-off mistake.

`-2`: During the creation of a hexadecimal digit this turned out to be more than 15 (0xF) which is not allowed. This may not happen if all binary digits are either 0 or 1.

`-3`: The Arguments given were either too many or too few. One (1) argument is expected.

`-4`: (since v1.0.1) The binary string given contained a non binary value. (e.g. 2)
## 2. Examples
`$ longBinaryStreamToHex.exe 10101111` returns 0 and prints AF to the console.