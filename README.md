# rflex
## A rust implementation of the (f)lex tool for lexical analysis.
The primary purpose of this work is the creation of a tool that follows the (f)lex tool file format and output; but rather than C it creates a rust file.
The input file is the standard .l file with the same structure as for the (f)lex tool but that now creates a lex.yy.rs file.
## Usage and file format
The utility is based on the documentation found here: https://docs.oracle.com/cd/E19504-01/802-5880/6i9k05dgg/index.html
