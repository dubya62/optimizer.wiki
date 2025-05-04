# Compilation

## CLI Argument Parsing
* Parse Command Line Arguments to get filenames to compile
* Get the name of the output file to write to

## Lexing
* Given a C source file, it is first broken into tokens

## Normalizing
* Remove comments
* Combine strings, floats, and integer literals into single tokens
* Handle preprocessor directive syntax before whitespace removal
* Remove whitespaces
* Handle storage class specifiers

## Preprocessing
* Handle preprocessor directives
    * define, undef
    * include
    * if, ifdef, ifndef, elif, endif, else

## Simplification
* Parse types
* Parse enums, structs, and unions
* Handle typedefs
* Handle pointers to structs, unions, and enums
* Handle array types
* Simplify do-while loops
* Generalize variables
* Parse functions

## Converter
* Break operations from returns
* Break operations from function calls
* Handle switch-case statements
* Handle if/else blocks
* Handle labels
* Remove breaks, continues, and loops

## Operator Converter
* Combine multi-token operators
* Convert assignment operators
* Convert type casts
* Convert unary operators
* Convert calls and accesses
* Break operations into 1/line
* Remove unary operators
* Convert prefix and postfix operators
* Remove logical or
* Remove logical and
* Ensure all if statements have an else clause
* Remove the arrow operator
* Remove or-equal operators
* Remove logical not
* Convert derefs to accesses





