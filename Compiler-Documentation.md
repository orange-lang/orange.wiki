# Orange Compiler Documentation 

Copyright &copy; 2014-2015 Robert Fratto. Licensed under the MIT License.

This file may not be copied, modified, or distributed except according to the terms of that license.

# Preface 

This documents describes the internal workings of the compiler when building and running Orange programs. It is intended to be used by people who wish to contribute to Orange, and not by users of the language.

This document will be updated frequently to provide more information on constructs and as constructs are added.

# Introduction

The Orange project is split up into three separate subprojects: `orange`, `helper`, and `libor`. 

- The `orange` subproject contains all the code for the `orange` binary, including code generation. 
- `helper` is a smaller subproject containing helper functions, like invoking a program or how to parse the parameters passed to `orange`. 
- `libor` is the smallest subproject, containing bootstrap code to link against when orange links a binary. 

This document will be split into sections to define each of the different sub projects in depth. The will be described in the order listed above, with `orange` being the largest of the three sections.

## Project Directory 

The project directory contains a few folders of note: `etc`, `include`, `lib`, `test`, and `tools`. 

The most important of these are the `tools` and `lib` folders. The `tools` folder contains only source files that will compile to an executable binary. Meanwhile, the `lib` folder contains source files that will compile to a library to be used by projects in `tools`. 

Next up, the `include` folder contains all the C++ header files for subprojects inside of `lib` and `tools`. 

The `test` folder contains a series of programs written in orange used to test the compiler. These tests can be ran using the `orange` binary. While inside of the project directory or any subdirectory, run `orange test`. It will detect the `orange.settings.json` at the root and look for a `test/` directory, running all the tests it finds.  

Finally, the `etc` folder holds all code (header files and source files) that were created externally outside of orange. At the time of writing, only git submodules exist inside of `etc`. 


# Subproject 1: orange

## Introduction

The `orange` subproject can be found in `tools/orange` from the root directory of the project. Header files can be found in `include/orange`.  

This subproject contains code for three different things: handling the orange binary parameters, running files, and building files. 

Orange depends on LLVM, a "compiler infrastructure." It is used by Orange to generate LLVM IR (intermediate representation) assembly, which LLVM can then run JIT or turn into an assembly. Orange also depends on Flex to generate lexemes and Bison to parse the lexemes. 

The process for running and building files is mostly the same. After the LLVM IR is generated, running files will run the main function of the IR, while building files will take the IR and export it as a binary native to your platform. More on how this works later.

## Command Line Parameters 

Orange uses the `helper` subproject to parse the exact data passed in, but Orange sets up the options available to the user. It is set up like a state machine. Initially, the program is in the main state. You can add options to the main state or other states for it to transition to. 

Each state can have other states it can transition to, but the state can not transition back. There are three states (other than the main state) in Orange:

1. `run`: Runs projects or files. Accepts `--debug` and `-D` as flags to set `DEBUG` mode. 
2. `build`: Builds projects or files to a native binary. Also accepts the debug flags.
3. `test`: Tests all files in the `test/` directory of the orange project.

The orange compiler is set up to be an Orange project so `orange test` will work; all that is required to do this is to have a file named `orange.settings.json` in the directory you want to be an Orange project. No contents are required; Orange just checks to see if the file exists.

### Run 

If `run` is the active state after parsing all options, we execute `doRunCommand`. 

The first thing `doRunCommand` does is checks to see if we passed in any files. At the time of writing, only one file can be passed in. If no files are passed in, we run the whole orange project (also not yet supported). Finally, we call `runFile` with the file we're trying to run. `runFile` returns a `RunResult` so we know what was the result of the run. If the result had any errors, we display them to the user.

#### BuildResult

`RunResult` inherits from `BuildResult`, so we will describe `BuildResult` first. `BuildResult`'s goal is to store information from the compiling process, such as errors, warnings, the file it was ran on, and how long it took to complete. A `BuildResult` is a bit of a misnomer: the function returning a `BuildResult` must construct one and call `start()` on it before the build starts. Afterwards, they must call `finish()` to tell the `BuildResult` to stop timing the build. 

#### RunResult

A `RunResult` is the same as `BuildResult`, except it also contains information about the return code from the program it just executed. 

### Build

If `build` is the active state after parsing all options, we execute `doBuildCommand.` It is mostly identical to `doRunCommand`, except it calls `buildFile`, which returns a `BuildResult`.

### Test 

If `test` is the active state after parsing all options, we execute `doTestCommand`. See the pattern? It is pretty simple: we first try to find the `test/` directory (if we're in an Orange project). After finding it, it recursively goes through all folders looking for `.or` files, and calls `runFile` on all of them. Errors are collected. If any run has an errors or doesn't return `0`, the test failed. 

Any subdirectory `orange test` finds that has an orange settings file in it will be ran as a project. As stated earlier, this is not yet supported, however. 

### runFile and buildFile

`runFile` and `buildFile` do one important thing: construct a `Runner` and either run or build the file, respectively. `Runner` will be described in the next section.

## Runner 

`Runner` is where most of the work happens. Its most important methods, `build` and `run` do mostly the same thing, which is compiling the program. At the end, they diverge. `build` will build the compiled module into a binary, while `run` will run it JIT. The rest of this section, however, will focus on compiling the program.

### Runner Construction 

When `Runner` is constructed, a few important things happen. The first thing is notifying the `GeneratingEngine::sharedEngine()` singleton that we are the active `Runner`. This is used by code constructs to talk to LLVM. 

After becoming the active `Runner`, we construct our global block, where all code will be added. The global block is actually the main function, called `__INTERNAL_main` in orange. This name cannot be duplicated in code as starting any identifier with an underscore is illegal. 

`__INTERNAL_main` is set up to return an integer, and has no parameters at the time of writing. It uses a global symbol table that we created. It is also set not to mangle the function name. Name mangling will be described in detail later. 

Next up, Orange creates an LLVM module. The LLVM module is where all of the LLVM IR code will be placed. This is arguably the most important line in the project. 

After we do some other setup tasks, we unset ourselves as the current `Runner`. 

### Build Setup

`Runner` sets itself as active again, and it will remain active until the end of the compile. First, we load in the file, and return an error if we can't find one. Compiler errors in Orange are either a `CompilerMessage` or an `std::runtime_error`. `std::runtime_error` is used for fatal internal compiler errors, while `CompilerMessage` is used for invalid programs passed in to Orange. It contains line number information, which is helpful for the user to pinpoint the issue. 

We do more setup stuff, including getting functions from Flex for the next section of code, and start our build to get time information at the end.

### Lexical Analysis 

For those who don't know, lexical analysis involves reading the source code and breaking it down into _lexemes_. A lexeme in Orange has a type and some information attributed with it. We represent these as _lexeme pairs_. For example, the line of code `a = 3 + 5` may be broken down into the lexeme pairs `<id, a> <op, => <num, 3> <op, +> <num, 5>` This is an abstract point of view, as their is no literal pair created in code. 

Flex is a tool used to create lexemes from source code. It uses regular expressions to accomplish this. You can see the list of regular expressions used and their resulting lexemes in `tools/orange/lexer.l`. 

The first thing we do is flush the Flex buffer to insure that we start new. It may not be empty if we had just ran another file. We also set `yyin` to let Flex know what file we're reading. From there, we call `yyparse`, which is actually part of the next section

### Parsing

For those who don't know, parsing involves taking the lexemes and assigning structure and precedence to them. For example, `a = 3 + 5` will be parsed as `(a = (3 + 5))`. Orange accomplishes this by using Bison, a tool that uses a described grammar file to parse the lexemes. You can see this file in `tools/orange/parser.y`. 

The result of running `yyparse` is an AST, where all the statements are stored inside the main function, set up from the `Runner` constructor. 

### Analysis  

Orange will then call `resolve()` on every object in the AST to resolve type information. More information will be given in the individual documentation for the AST classes. 

### Code generation

Finally, Orange calls `Codegen()` on the main function. This will generate all LLVM IR code for everything in the AST. Like `resolve()`, more information will be given in the individual documentation.

## AST 

The abstract syntax tree will now be documented, along with all of its classes. This will be a rather hefty section, as there are many subclasses Orange uses. 

### CodeElement

`CodeElement` is the very base class for the AST. It only contains information for where code is located in the file. It is used by anything that will throw a `CompilerMessage` so the user knows where their mistake lies. 

### ASTNode 

`ASTNode` is the class that contains code generation information. It contains methods for getting types, resolving, and generating code. An instace of `ASTNode`, and not one of its subclasses, will do nothing when code generated. It also has no type. 

### Statement 

`Statement` is the class for any elements of code that do not return a value. For example, declaring functions is a statement, while creating `3 + 5` is an expression. 

### Expression 

An `Expression` is the base class for any elements of code that **do** return values. `3 + 5` returns a value of 8, and is therefore an `Expression.`

`Expression` contains two more methods: `isSigned()` and `isConstant()`. This is used by the compiler to get information about whether an expression is unsigned or signed. isConstant is used mostly for optimization, although sometimes Orange may require a constant expression, as a constant expression can be resolved at compile time. 

### AnyType

An `AnyType` in Orange is a class used to define types for classes in the AST. As the name suggests, it can be any type, including arrays and pointers. 

### AddressOfExpr

Example: `&a`

`AddressOfExpr` is used to get the address of a variable. It has one component: the expression. In the example above, `a` is the expression.  

Its implementation is actually very simple. As any variable is already a pointer in Orange, we just return that pointer. Generally, when using variables, we will load in the value of the pointer. We bypass that here to give the user the address. 

Orange will verify that the expression given to this class returns a pointer.

### AnyID 

Example: `a`

`AnyID` is a construct of the strategy design pattern. It searches the symbol table for its single component, an ID. In the example above, `a` is that ID. If it found it in the symbol table, it uses that as the construct if it is not a `VarExpr`. 

If the `ASTNode` found in the symbol table is a `VarExpr`, it is ignored. Orange requires every instance of using an ID that is a variable to be a unique instance of `VarExpr`. Therefore, by default, `AnyID` will generate a new `VarExpr`. 

### ArrayAccess 

Example: `a[0]`

`ArrayAccess` has two components: an expression to serve as the variable component, and an expression to serve as the index component. In the example given above, `a` is the variable and `0` is the index. 

`ArrayAccess` will verify that the variable component is an array or a pointer, as pointers can also be indexed. 

### ArrayExpr

Example: `[0, 1, 2, 3]`

`ArrayExpr` holds a list of elements to store in an array. When generated, it will generate all elements and store them as indices into an array object. 

### BinOpExpr

Example: `3 + 5`

`BinOpExpr` is the largest class in Orange. It contains methods for doing any kind of binary operation. A binary operation is any mathematical operation to occur between two numbers. Orange also handles `||` and `&&` here. 

A `BinOpExpr` between an unsigned and a signed integer is a signed operation. 

### Block

A `Block` is the base class for other statements that have blocks of code, such as functions. It holds a list of statements. 

### CastExpr 

Example: `(int)3.5`

A `CastExpr` is a simple class that takes a type and an expression. It will generate the expression and cast its result to the type supplied. The two types must be compatible, however. 

### CommaStmt 

Example: `a = 5, b = 6, c = 7`

`CommaStmt` is used by the parser to generate a list of expressions separated by commas. Despite accepting expressions, `CommaStmt` is a statement and therefore does not have a value. 

### CondBlock

`CondBlock` is similar to a block, but has an expression assigned to it. It is used by `IfStmt`. It accepts `inverted` as a parameter in its constructor to support `unless` statements.

### DerefExpr 

Example: `*a`, where `a` is a pointer. 

`DerefExpr` gets the value stored at the memory location that a pointer is pointing to. 

### DotExpr 

Example: `Status.PENDING`, where `Status` is an enum. 

`DotExpr` is used for getting the values of an enum, but it will be used in the future to access members of a class. It accepts an `AnyID` on the left-hand side of the expression and a string on the right-hand side.

### EnumStmt

Example: 

```
enum Status
    PENDING
    RUNNING
    STOPPED
end
```	
	
An `EnumStmt` contains the name of an enum and all of its members, with or without values. 

### ExplicitDeclStmt 

Example: `int a = 5` 

While variables may be defined with just a `BinOpExpr`, like `a = 5`, sometimes it is useful to declare a variable with its type. `ExplicitDeclStmt` is the construct used to achieve this. 

### ExternFunction 

Example: `extern int32 printf(char *s, ...)` 

`ExternFunction`s are just used to reference functions that will be linked in later. In the example, we reference the `printf` function in the standard C library. 

`ExternFunction` takes a `ParamList`. `ParamList` are a list of `VarExpr` which has a getter and settor for making it a variable argument list. A `ParamList` is a variable argument list when `...` is included. 

### FuncCall

Example: `foo(3, 5)`

`FuncCalls` simply call functions defined earlier. Forward declaration is not supported in Orange. 

### FunctionStmt 

Example:

``` 
def foo(a, b)
	return a + b
end
```

`FunctionStmt`s are the construct used to define functions. It creates a generic function when one or more of the parameters to a function are not given a defined type.

### IfStmts

Example: `return 0 if a == 5` 

`IfStmts` contain a list of Blocks. All the blocks except for the last block must be a `CondBlock`, and there must be at least one `CondBlock`. The first `CondBlock` is always an `if` statement, and the rest are `elif`. Finally, if the last block is a regular `Block`, it is treated as an `else` block.

### IncrementExpr 

Example: `a++` or `--a` 

`IncrementExpr` actually supports incrementing or decrementing an expression. It also supports pre- or post-incrementing.

### Loop

Example: `a++ for (i = 0; i < 10; i++)`

The `Loop` statement handles all forms of loops, including `for`, `while`, `do while`, and `forever`. 

### LoopSkip

Example: `continue` or `break` 

`LoopSkip` supports skipping to the next loop iteration or breaking out of the loop early. 

### NegativeExpr 

Example: `-a` 

`NegativeExpr` is used to get the negative value of the expression. The example above is the equivalent of `0 - a`, but is not code generated this way.

### ReturnStmt 

Example: `return 0`

`ReturnStmt` finds the current function and adds a return statement to it. It ensures that the type the line is returning matches the return type of the function. It'll try to cast the value if it can to the appropriate type.

### TernaryExpr 

Example: `a == 3 ? 5 : 2`

`TernaryExpr` is how ternary operators are handled. 

### VarExpr

Example: `a` 

`VarExpr` is the construct that simply stores a variable. It can optionally have a type, and be denoted as constant. It will look in the symbol table for other `VarExpr`s with the same name to find its type if its type is not assigned. Any reference to a variable in Orange is a `VarExpr`.

# Subproject 2: helper 

Helper is a small subproject: it contains the state engine code used to parse command line options, and has functions for calling the linker. On windows `gcc.exe` is called instead of `ld` as `gcc.exe` seems to compile programs better than calling `ld` directly does.

# Subproject 3: libor 

`libor` is a very tiny subproject that only has bootstrap assembly code. On OS X, Linux, and Windows it will simply set up the stack, call `__INTERNAL_main`, and exit. 

