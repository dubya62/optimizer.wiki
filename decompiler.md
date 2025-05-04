The primary file, `"decompiler.py"` that parses tokens from the input function in order to translate to C code. 

End of `C -> IR -> C pipeline`; can see full process here: https://github.com/dubya62/optimizinator69420.

Object-oriented around the language being converted to from IR so that multiple languages could be added in the future. 

# IRToCDecomplier Class

# Generating C code
  - Takes in an IR Function object containing:
     * mapping of variable to respective types ex. `"#1":"i32"`, 
     * required libraries ex. `["include <stdio.h>"]`, and 
     * any external libraries required ex. `{"#3":"printf"}`

  - Always includes stdint.h for portability of variable types across architectures.
  - Calls the below functions to parse through the IR tokens, where each line of C code is an index in a list.

  **- Returns formatted C code as a string.**

# Handling tokens
  - Processes IR tokens and translates them into C statements.

# Handling if-else blocks
  - Contains a `"parse_block"` function that handles any code within the if & else statements, including recursive if & else handling.

# Handling operations
  - Handles all simple arithmetic operations including:
      modulus,
      xor,
      bitwise and,
      bitwise or,
      subtraction,
      addition,
      less than,
      greater than,
      multiplication,
      division,
      right shift,
      left shift,
      set equal to
  - Handles more complex operators like access (list access), ref & deref (pointers), call, goto, labels, and external variables

# Handling variables
  - Given primitive types, map to C variable types using the `stdint.h` library to ensure our goal of platform independence.

# Usage & Testing
Example test case can be seen with test.py:
```class Function:
    def __init__(self, name:str, input_variables:list[str], tokens:list[str]):
        self.name = name
        self.input_variables = input_variables
        self.tokens = tokens
TEST_INCLUDED_LIBRARIES = ["#include <stdio.h>"]
TEST_EXTERNAL_VARIABLES = {"#3":"printf"}
TEST_TYPES = {
        "#1":"i32",
        "#2":"u8**", 
        "#3":"i32", 
        "#4":"i32",
        "#5":"i32",
        "#6":"i32",
        "#7":"i32",
        "#8":"i32",
        "#9":"i32",
        "#10":"u8*",
        "#11":"i32",
        "#12":"i32",
        "#13":"i32*",
    }
TEST_NAME = "test"
TEST_INPUT_VARIABLES = ["#13", "#1", "#2"]
TEST_TOKENS = ['#7', '=', '#1', '<', '2', ';',
                'if', '#7', 
                '{', '#10', '=', '"HELLO, WORLD!\\n"', ';',
                '#3', 'call', '#10', ';', 
                '#11', '=', '10', '*', '3', ';', 
                '#12', '=', '#11', '-', '2', ';', 
                '#8', '=', '#12', ';', 
                '#13', 'access', '0', '=', '#8', ';', 
                'return', ';', '}', 
                'else', '{', '}', 
                '#4', '=', '2', ';', 
                '#5', '=', '0', ';', 
                '#6', '=', '#4', '/', '#5', ';', 
                '#9', '=', '#6', ';', 
                '#13', 'access', '0', '=', '#9', ';', 
                'return', ';'
                ]
TEST_FUNCTION = Function(TEST_NAME, TEST_INPUT_VARIABLES, TEST_TOKENS)
COMPILED_CODE = IRToCDecompiler(TEST_FUNCTION, TEST_TYPES, TEST_INCLUDED_LIBRARIES, TEST_EXTERNAL_VARIABLES).generate_c_code()
```

The resulting code in C has been checked with **cppcheck** and **GCC's -Wpedantic** to ensure it can hold up to the C standard, as well as check for portability issues across 64-bit operating systems. With the test cases we have now, the resulting code theoretically would also compile on a 32-bit system, but we have no way to know for sure at this time. 


# Newest Release
* New release now uses a much more lax typing system
* Since the compiler got a new version, it simply pulls the types from the compiler's output tokens

## Type handling
* If a token does not have a type (i.e. an intermediate result), its value is simply substituted wherever it appears

## Structure, Union, and Enum handling
* Structures, unions, and enums now have their special tokens.
* From those special tokens, one can get the original definition of the structure/union/enum
* Accesses can get the original member name from their variable token

## Function calls
* Function calls now also use a special token to prevent difficulties with the comma operator

## Libraries
* The libraries (system and user) are carried directly from the compiler to the decompiler