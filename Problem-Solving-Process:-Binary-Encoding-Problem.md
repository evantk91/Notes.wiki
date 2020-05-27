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
* in order to accomplish this, we need to convert the character to ASCII
* once we have the ASCII value, the ASCII value can be converted to binary
* lets first write tests for decimal to binary: 
```
describe("decimalToBinary", () => {
    it("should encode 0 to binary", () => {
        const input = 0
        const output = [0, 0, 0, 0, 0, 0, 0, 0]
        const result = decimalToBinary(input)
        assert.deepEqual(result, output)
    })

    it("should encode 1 to binary", () => {
        const input = 1
        const output = [0, 0, 0, 0, 0, 0, 0, 1]
        const result = decimalToBinary(input)
        assert.deepEqual(result, output)
    })
})
```
 * then, we can determine a function to pass this test
```
function decimalToBinary(decimal) {
   if (decimal === 0) {
       return [0, 0, 0, 0, 0, 0, 0, 0]
   }

   const binary = []
   while (decimal) {
       const remainder = decimal % 2
       binary.push(remainder)
       decimal = Math.floor(decimal / 2)
   }

   return binary
}
```
* The issue is that the binary number returned is not an 8-digit number we need a function that pads the number with zeroes
* Lets write tests:
```
describe("padBinary", () => {
    it("should not pad a full binary number", () => {
        const input = [0, 0]
        const result = padBinary(input, 2)
        assert.deepEqual(result, input)
    })

    it("should pad a 1 position number to 2", () => {
        const input = [0]
        const output = [0, 0]
        const result = padBinary(input, 2)
        assert.deepEqual(result, output)
    })

    it("should pad a 1 position number to 8", () => {
        const input = [0]
        const output = [0, 0, 0, 0, 0, 0, 0, 0]
        const result = padBinary(input, 8)
        assert.deepEqual(result, output)
    })
})
```
* then, lets write the function:
```
function padBinary(binary, size) {
    if(binary.length == size) {
        return binary
    }

    const length = binary.length
    while(length < size) {
        binary.unshift(0)
        size--    
    }

    return binary
}
```
* Now, we can convert decimals to 8-bit binary numbers as follows:
```
function decimalToBinary(decimal) {
   if (decimal === 0) {
       return [0, 0, 0, 0, 0, 0, 0, 0]
   }

   const binary = []
   while (decimal) {
       const remainder = decimal % 2
       binary.unshift(remainder)
       decimal = Math.floor(decimal / 2)
   }

   return padBinary(binary, 8)
}
```
* Then, we can convert characters to ASCII then to binary:
```
function characterToBinary(char) {
    const ascii = char.charCodeAt(0)
    return decimalToBinary(ascii)
}
```
* which fulfills the initial test converting 'A' to the appropriate binary
## Convert String to 32-bit Binary
* we need to convert the string to a 32-bit binary number. The tests are written as follows:
```
describe("stringToBinary", () => {
    it("should convert 'A' to 32-bit binary", () => {
        const string = 'A'
        const binary = [
          0, 0, 0, 0, 0, 0, 0, 0,
          0, 0, 0, 0, 0, 0, 0, 0,
          0, 0, 0, 0, 0, 0, 0, 0,
          0, 1, 0, 0, 0, 0, 0, 1  
        ]
        const result = stringToBinary(string)
        assert.deepEqual(result, binary)
    })

    it("should convert 'FRED' to 32-bit binary", () => {
        const string = 'FRED'
        const binary = [
          0, 1, 0, 0, 0, 1, 0, 0,
          0, 1, 0, 0, 0, 1, 0, 1,
          0, 1, 0, 1, 0, 0, 1, 0,
          0, 1, 0, 0, 0, 1, 1, 0  
        ]
        const result = stringToBinary(string)
        assert.deepEqual(result, binary)
    })

    it("should convert ' :^)' to 32-bit binary", () => {
        const string = ' :^)'
        const binary = [
          0, 0, 1, 0, 1, 0, 0, 1,
          0, 1, 0, 1, 1, 1, 1, 0,
          0, 0, 1, 1, 1, 0, 1, 0,
          0, 0, 1, 0, 0, 0, 0, 0  
        ]
        const result = stringToBinary(string)
        assert.deepEqual(result, binary)
    })
})
```
* we can use the written character to binary function and the binary padding function to convert to a 32-bit binary number as follows:
```
function stringToBinary(string) {
    let binary = []
    for (let i = 0; i < string.length; i++) {
        let char = string[i]
        binary.unshift(...characterToBinary(char))
    }

    return padBinary(binary, 32)
}
```
## Bringing It All Together
* Now, we can:
  * convert the string into binary by:
    * converting each character into binary, after converting the character to ASCII, and converting the decimal into binary
    * padding each character binary to 8 bits
    * padding each string binary to 32 bits
  * scramble the 32-bit binary according to the given mapping
  * converting the scrambled binary number into a decimal
* Now, lets put it all together
```
function encode(string) {
    const binary = stringToBinary(string)
    const scrambledBinary = scrambleBits(binary)
     
    return binaryToDecimal(scrambledBinary) 
}
```
* Our encoding works!