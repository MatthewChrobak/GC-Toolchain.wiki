# Requirements
Windows 10, Visual Studio 2019, .Net Core 3.1

# Building GCT on Windows 10
1. Clone the repository https://github.com/MatthewChrobak/GC-Toolchain.git
2. Verify all tests pass by pressing `R` then `A` while hlding down `ctrl`
3. Build the solution by pressing `ctrl+shift+B`
4. Open the DEBUG/RELEASE folder (or whatever configuration you had set) and locate the path `GC-Toolchain\source\GCT\bin\Debug\netcoreapp3.1\` and add it to your system's path.

# Usage
On a commandline, use the command `GCT` trailed by various flags of your choosing to build your applications.

## Folder Flag
Usage: `GCT -f FILEPATH`

Specifies a folder where all the external resources should live, and generates them if they do not exist. If the folder does not exist, it is created.
| Resource | Name in FOLDERPATH |
| --- | --- |
| Token Configuration Filepath | tokens |
| Syntax Configuration Filepath | syntax |
| Source Filepath | program |
| Report Filepath | report |
| Code Generation Visitor Folder | codegeneration/ |
| Semantic Visitor Folder | semantics/ |
| Post Build Script Path | build.ps1 |
| InstructionStream FilePath | output.ir |

If any external resource above does not exist, it is created.

## Token Configuration Flag
Usage: `GCT [-t|-token|-tokens] FILEPATH`

Specifies the location of the token configuration file.

## Syntax Configuration Flag
Usage: `GCT -s FILEPATH`

Specifies the location of the syntax configuration file.

## Program Flag
Usage: `GCT [-sourcefile|-program|-p] FILEPATH`

Specifies the location of the primary sourcefile to undergo compilation.

## Semantics Flag
Usage: `GCT -semantics FOLDERPATH`

Specifies the location of the folder containing semantic visitors.

## Code Generation Flag
Usage: `GCT -codegen FOLDERPATH`

Specifies the location of the folder containing code generation visitors.

## InstructionStream Output Flag
Usage: `GCT -i FILEPATH`

Outputs the contents of the instructionstream after the code generation phase to a file. 

## Verbose Flag
Usage: `[-v|-verbose]`

Enables the log's verbose channel allowing for more detailed log messages.

## Report Flag
Usage: `GCT [-r|-report] NAME`

Generates an HTML report with information collected during the compilation process. Particular sections of the report can be enabled with subsequent flags.

| Report Flag | Corresponding Section Content
| --- | --- |
| -all | Enables all the below flags |
| -nfa | Displays the final token lexer NFA |
| -tokenstream | Displays the tokens extracted from the input program |
| -grammar | Displays the fully expanded grammar |
| -ast | Includes the JSON representation of the AST |
| -lrstates | Displays the LR parsing states |
| -lrtable | Displays the LR parsing table |
| -lrtrace | Displays the LR parsing trace |
| -symboltables | Displays the generated symbol tables and their contents |