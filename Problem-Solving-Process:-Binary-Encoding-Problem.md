## The Problem
Write a function that will take a string with 1-4 characters, ASCII encode them, pad the result to 4 bytes, and then scrambles the resulting bits in the following format. You may not treat any of the binary numbers as strings. The encoding is as follows:

A-B-C-D-E-F-G-H I-J-K-L-M-N-O-P Q-R-S-T-U-V-W-X Y-X-A-B-C-D-E-F

A-I-Q-Y-B-J-R-Z C-K-S-A-D-L-T-B E-M-U-C-F-N-V-D G-O-W-E-H-P-X-F

## Solution
* As a first step, we set up the encoding examples:
```
const assert = require('assert');
const { encode } = require('../index')

describe("Encoding examples", () => {
    it("returns the correct decimal value for 'A'", () => {
        const input = "A";
        const output = 16777217;

        const encoded = encode(input);

        assert.ok(encoded === output);
    })
})
```
* initially, hard code the return value for encode to test the framework
```
module.exports = {
   encode,
}

function encode() {
   return 16777217
}
```
* add the other encoding examples:
```
const assert = require('assert');
const { encode } = require('../index')

describe("Encoding examples", () => {
    it("returns the correct decimal value for 'A'", () => {
        const input = "A";
        const output = 16777217;

        const encoded = encode(input);

        assert.ok(encoded === output);
    })

    it("returns the correct decimal value for 'FRED'", () => {
        const input = "FRED";
        const output = 251792692;

        const encoded = encode(input);

        assert.ok(encoded === output);
    })

    it("returns the correct decimal value for ' :^)'", () => {
        const input = " :^)";
        const output = 79094888;

        const encoded = encode(input);

        assert.ok(encoded === output);
    })
})
```
* this will give you a basis for decomposing the problem

* lets start and the end and work backward => if I have a binary number, can we get the equivalent encoded number?

## Convert Binary Number to Decimal
* Lets review binary:
  * binary is base 2 numeral system
  * For example, 01011001 represents 89, since 2^6 + 2^4 + 2^3 + 2^0 = 89

* we need to take the 32-bit binary number and get the encoded number

* Lets write a test suite to test turning a binary into a decimal
```
describe("binaryToDecimal", () => {
    it("converts 0 from binary to decimal", () => {
        const binary = [0]
        const decimal = 0
        const convertedBinary = binaryToDecimal(binary);
        assert.ok(convertedBinary === decimal);
    })

    it.skip("converts 16777217 from binary to decimal", () => {
        const binary = [
           0, 0, 0, 0, 0, 0, 0, 1,
           0, 0, 0, 0, 0, 0, 0, 0,
           0, 0, 0, 0, 0, 0, 0, 0,
           0, 0, 0, 0, 0, 0, 0, 1,       
        ]

        const decimal = 16777217

        const convertedBinary = binaryToDecimal(binary);

        assert.ok(convertedBinary === decimal);
    })
})
```
* specifying "skip" skips the test
* we can write binaryToDecimal to get the test for zero to pass:
```
function binaryToDecimal(binary) {
   reutrn binary.reduce((sum, bit, index) => {
      return sum;
   }, 0)
}
```
* lets test the next level example:
```
describe("binaryToDecimal", () => {
    it("converts 0 from binary to decimal", () => {
        const binary = [0]
        const decimal = 0
        const convertedBinary = binaryToDecimal(binary);
        assert.ok(convertedBinary === decimal);
    })

    it("converts 1 from binary to decimal", () => {
        const binary = [1]
        const decimal = 1
        const convertedBinary = binaryToDecimal(binary);
        assert.ok(convertedBinary === decimal);
    })

    it("converts 2 from binary to decimal", () => {
        const binary = [1, 0]
        const decimal = 2
        const convertedBinary = binaryToDecimal(binary);
        assert.ok(convertedBinary === decimal);
    })
})
```
* to convert binary to decimal, we reverse the indices of binary array and use the indices to accumulate the value of the decimal. If there is a bit, add value using the index.
```
function binaryToDecimal(binary) {
    return binary.reverse().reduce((sum, bit, index) => {
        return (bit)
            ? sum + Math.pow(2, index)
            : sum
        return sum;
    }, 0)
}
```
## Aside: Why Golang vs. JavaScript
* dealing with binary requires low level language
* JavaScript is compiled into C++ and then complied down further
* golang is its own language thus would do this orders of magnitude faster

## Scrambling the binary number
* get the scrambled binary number from the 32-bit binary number
* lets write a test based on the given information:
   ```
   describe("scrambleBits", () => {
       it("should scramble the bits from example #1 correctly", {
           const inputBinary = [
               0, 0, 0, 0, 0, 0, 0, 0,
               0, 0, 0, 0, 0, 0, 0, 0,
               0, 0, 0, 0, 0, 0, 0, 0,
               0, 1, 0, 0, 0, 0, 0, 1
           ]
    
           const outputBinary = [
               0, 0, 0, 0, 0, 0, 0, 1,
               0, 0, 0, 0, 0, 0, 0, 0,
               0, 0, 0, 0, 0, 0, 0, 0,
               0, 0, 0, 0, 0, 0, 0, 1
           ]
    
           const result = scrambleBits(inputBinary)
    
           assert.equal(result, outputBinary)
       })  
   })
   ```
* write the function scrambleBits to map the input binary number to the output using the encoding given. The mapping can be coded into an object using pattern recognition.
   ```
   function scrambleBits(inputBinary) {
      const mapping = {
           0: 0,
           1: 4,
           2: 8,
           3: 12,
           4: 16,
           5: 20,
           6: 24,
           7: 28,
           8: 1,
           9: 5,
           10: 9,
           11: 13,
           12: 17,
           13: 21,
           14: 25,
           15: 29,
           16: 2,
           17: 6.
           18: 10,
           19: 14,
           20: 18,
           21: 22,
           22: 26,
           23: 30,
           24: 3,
           25: 7,
           26: 11,
           27: 15,
           28: 19,
           29: 23,
           30: 27,
           31: 31, 
       }

       const outputBinary = []
       for (let i = 0; i < inputBinary.length; i++) {
           outputBinary[mapping[0]] = inputBinary[i]
       }

       return outputBinary
   }
   ```
## Converting String to Binary Number
* how do I get the binary 32-bit number?
* we need to get the binary representation of each character
* lets write the appropriate test:
```
describe("characterToBinary", () => {
    it("should encode 'A' in binary", () => {
        const input = 'A'
        const output = [0, 1, 0, 0, 0, 0, 0, 1]
        const result = characterToBinary(input)
        assert.deepEqual(result, output)
    })
})
``` 
