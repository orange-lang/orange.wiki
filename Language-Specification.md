# Orange Specification Draft 1 
Copyright &copy; 2014-2015 Robert Fratto. Licensed under the MIT License.

This file may not be copied, modified, or distributed except according to the terms of that license. 

## Table of Contents

1. Introduction
	1. Specification Notation
2. Language 
	1. Language Overview
	2. Source Notation
	3. Type System
	4. Operators 		
	5. Variables
		1. Type morphing
	6. Arrays
		1. Array range
	7. Strings
	8. Loops
		1. For Loops
		2. Forever loops
		3. While loops
		4. Do While loops
		5. For In loops
	9. Conditionals
		1. If statement
		2. Unless statement
		3. Switch statement
        4. Ternary operator
	10. Functions
		1. Generics
		2. Name mangling
		3. Arrays in Functions
                4. External functions
	11. Pointers
	12. Classes 
    13. Enum
	14. Modules
	15. Preprocessor Macros
	16. Inline assembly
	17. Exceptions
	18. Operator overloading
3. Compiler


## 1. Introduction

This document is intended to be the primary reference and specification for the Orange programming language. It is broken down into three sections:

1. Introduction
2. Language
3. Compiler 

Section two illustrates how to use the language and how to write source files. The last section goes into detail about how to create executables with either a single file or a project.

Note that although this specification tries to be exhaustive, it does not reflect the current implementation status in Orange. The best way to see if a feature is implemented in Orange is by searching through the `test/` directory. 

Also note that this is a draft; anything mentioned here may not be final and can be changed at any time. The current draft is a best place to see where the language is headed.

## 1.1. Specification Notation

Throughout this document, the following notation will be used:

- Optionals will be wrapped with `[[` and `]]`. For example, `hello [[world]]` would mean the phrases `hello` and `hello world` are both valid.  
- An `*` following optionals indicates that it can be repeated 0 or more times. 
- A `+` following optionals indicates that it must exist at least one time. 
- Terms which can be replaced with any other content are wrapped with `_`. For example, `hello, _name_` means that `hello, Austin` and `hello, April` are both valid strings.
- Anything else is literal, unless otherwise noted.

## 2. Language

This section will outline all of the general features that can be used to make an Orange application. As a compiled language, Orange offers the choice to be used without a standard library, so this section will be written without using any of the planned standard library. 

## 2.1. Language Overview

Orange is a language designed to give the users choice: at the most basic form, it is written just like any scripting language, but the combination of the Orange runtime and a smart compiler turns your simple source code into a powerful compiled native assembly. 

Orange does not have a `main` function; the code you write inside of your source file directly is the main function itself. This means you can have a program that returns 0 all in one line:

`return 0` 

Returning anything other than an integer in your main function is valid, but will generate a compiler warning.

## 2.2. Source Notation

Orange source code files are compiled with UTF-8. All of the keywords defined for Orange are using standard ASCII characters, but users could define a function with any UTF-8 sequence, including emoji!  

The compiler ignores most whitespace, with the exception of newlines. Newlines are treated as the `;` of Orange (although Orange's parser will expect a statement to end in either a newline or a semicolon). Multiple blank lines are ignored. 

Comments in Orange start with `#`. Once the compiler sees a `#`, the rest of the line is ignored. There is no current support for multiline comments.

Here is an exhaustive list of all keywords defined in Orange:

1. false
2. true
3. def
4. return
5. if
6. elif
7. else
8. end
9. for
10. forever
11. loop
12. continue
13. break
14. do
15. while
16. when
17. unless
18. class
19. using
20. public
21. private
22. package
23. export
24. extern
25. shared
26. const
27. char
28. int
29. uint
30. float
31. double
32. int8
33. uint8
34. int16
35. uint16
36. int32
37. uint32
38. int64
39. uint64

Note that all of these keywords are reserved, but may not have any current functionality in Orange.

## 2.3. Type System

Every variable and expression has a type in Orange. Orange defines the following basic types for use in source programs:

1. bool
2. int8 (or char)
3. int16
4. int32
5. int64 (or int)
6. uint8
7. uint16
8. uint32 
9. uint64 (or uint)
10. float
11. double

As you would expect, the difference between `int` and `uint` is that `uint` is unsigned, and the difference between `int8` and `int16` is that `int8` takes up 8 bits, while `int16` takes up 16 bits.

The size of a type or variable can be accessed via `sizeof`:

    sizeof _variable or type_

The `sizeof` operator returns a `uint64`, and can be used in expressions (`3 + sizeof a`)

`sizeof` can also be given parenthesis for readability. e.g., both `sizeof(int)` and `sizeof int` are valid expressions. 

The listed types were ordered by `type precedence`, from lowest to highest. This means that doing an operation between two types of unmatching types will have the type of the lower precedence casted to the other type. 

By default, a costant number in Orange, like `5`, is a signed 64-bit integer (a/k/a `int` or `int64`). You can append suffixes to a constant number to give it a different type:

- `u` for unsigned (defaults to 64-bit)
- `u8` for unsigned 8-bit
- `u16` for unsigned 16-bit 
- `u32` for unsigned 32-bit
- `u64` for unsigned 64-bit 
- `i` for signed (defaults to 64-bit)
- `i8` for signed 8-bit
- `i16` for signed 16-bit
- `i32` for signed 32-bit
- `i64` for signed 64-bit
- `f` for float (only works with floating point numbers)

Any floating point number requires a decimal plus one digit, like `5.0`. By default, a floating point number is a `double`, unless specified with the suffix `f`. That is to say, `5.0f` is a `float`. 

## 2.4. Operators 

The following are the operators in Orange: `+`, `-`, `*`, `/`, `++`, `--`, `+=`, `-=`, `*=`, `/=`, `%`, `&&`, `||`, `and`, `or`, `xor`, `^`, `&`, `|`, `<`, `>`, `-`, `!`, `>=`, `<=`, `==`, `!=`

Note that `&` and `|` are bitwise operators, and `&&` and `||` are the boolean ones. `and` and `or` are aliases to `&&` and `||` respectively. 

## 2.5. Variables

A variable in orange does not need to be declared with a type, although it can. Below are the following ways to declare an integer variable `a`, giving it the value of `5`. 

1. `int a = 5`
2. `a = 5`
3. `a <- 5`

Option 1 declares `a` as an `int`, and locks down `a` to remain as an integer (more on this in section `2.4.1`). Declaring `a` multiple times with option 1 will result in a compilation error.

Option 2 will declare `a` as an integer if it doesn't exist in the current scope or any parent scope. Otherwise, it will assign the value of 5 to `a`. The type of `a` is not locked down, and is initially assigned to `int`, the type of its initial value. 

Finally, option 3 will declare `a` if it doesn't exist in the current scope only (it will be declared in the current scope regardless of whether or not `a` exists in a parent scope). Like option two, the type of `a` is not locked down, and is initially assigned to the type of its initial value (an `int`). 

Using `<-` will only create a variable in the current scope if it does not exist; once the variable exists, it acts exactly as a normal assign (e.g., `=`). 

## 2.5.1 Type morphing 

In section `2.4` I mentioned that types may or may not be "locked down." If a variable is not "locked down," its type can be promoted to one of a higher precedence. This means that `a` from section `2.4` can turn into a `double` if you do one of the following:

    a = 5   # initial declaration of a. it is an unlocked int 
    a = 5.0 
    a += 5.0 
    a -= 5.0
    a *= 5.0
    a /= 5.0

To simplify, if an unlocked variable is assigned a value of a higher type precedence, that variable will morph to become the new type. 

Note that type morphing happens at compiletime, not runtime. 

## 2.6. Arrays

Arrays in Orange use the following syntax:

    [ _expression_ [[ , _expression 2_ ]] * ]

For example, `[4]` and `[1, 2, 3, 4]` are both valid arrays. In both of these examples, the arrays are of type `int[]`. Like variables, the type of arrays use data morphing. The type of the array is determined by the largest precedence element of the array. That is to say, if one of the elements is a double, the array is a `double[]`. 

Arrays, like in C, can be used as pointers. See section 2.11 for more information.

Similar to regular variables, arrays can morph, too: 

	a = [0, 1, 2]
	a[0] += 0.5 # a should be an array of doubles now 

	if a[0] >= 0.5 
		# this code will execute!
	end
	

## 2.6.1 Array range

You can use `[ _value 1_ .. _value 2_]` to exclusively create an array of values. Mathematically, it will produce the range `[_value 1_, _value 2_)` For example, `[0..10]` produces the array `[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]`. If you wish to have an inclusive range, `[ _value 1_ ... _value 2_ ]` will include all values. That is to say `[0...10]` will have `10` included in the range, indicating a mathematical range of `[_value 1_, _value 2_]`.

## 2.7. Strings

Strings in Orange are similar to strings in other programming language: any content wrapped in double quotes count as a string. 

The type of a string is `char[]` (equivalent to `int8[]`). 

Strings are not used in data morphing.

## 2.8. Loops

There are five types of loops in Orange: `for`, `forever`, `while`, `do ... while`, and `for ... in`.

## 2.8.1 For Loops

`for` loops, like in C, have an initializer, condition, and afterthought component before the body of code. 

    for ( _initializer_ ; _condition_ ; _afterthought_ )
        [[ _code_ ]] 
    end 

For example:

    sum = 0
    
    for (i <- 0; i < 10; i++)
        sum += i
    end 

Will sum up all of the numbers from `0` to `10`. Notice that I used `<-` in the initializer; this is to verify that the variable `i` exists in the scope of the for loop, and is not modifying an `i` in some parent scope. 

Note that the condition component of the for loop must be a boolean value. 

Orange also supports a single-line `for` loop where the body is placed before the `for` component:

    _code_ for ( _initializer_ ; _condition_ ; _afterthought_ )

Or, with our example:

    sum = 0
    sum += i for (i <- 0; i < 10; i++)

## 2.8.2. Forever loops 

Forever loops are just inifite for loops. They are equivalent to using `for(;;)` or `while(true)`. 

    forever do
        [[ _code_ ]]
    end

    # or 

    _code_ forever 

## 2.8.3. While loops

While loops are similar to for loops, but only with the condition component of the loop:

    while _condition_
        [[ _code_ ]]
    end 

Like `for` and `forever` loops, `while` loops support one-line loops:

    _code_ while _condition_

Similarly to `for` loops, the condition of the while loop must be a boolean type.

## 2.8.4. Do While Loops

Do while loops are equivalent to while loops, execept that the test for the condition is done _after_ running the code (i.e., it is a post-test loop).

    do
        [[ _code_ ]]
    end while _condition_ 

## 2.8.5 For In Loops

`for...in` loops are Orange's implementation of a `foreach` loop. However, this requires the standard library to be used, so view section 3.8 for more information.

## 2.9. Conditionals

Orange provides three types of conditionals: `if`, `unless`, and `switch`.

## 2.9.1 If Statement

    if _condition_
        [[ _code_ ]]
    end

    # or 

    _code_ if _condition_

Like all if statements, the code will be conditionally executed if and only if the condition (which must be a boolean type) is true. 

For example, 

    a = -6
    a = -a if a < 0

There are also `elif` statements, and `else` statements. Both `elif` and `else` are optional, but I'll provide the full syntax below for completing an `if...elif...else` statement:

    if _condition_
        [[ _code_ ]]
    elif _condition_
        [[ _code_ ]]
    [[ _more elifs, if needed_ ]]
    else 
        [[ _code_ ]]
    end 

Note that you can not do `elif`s and `else`s in one line. 

## 2.9.2 Unless statement 

    unless _condition_
        [[ _code_ ]]
    end 

    # or 

    unless _condition_
        [[ _code_ ]]
    else
        [[ _code_ ]]
    end

    _code_ unless _condition_

The unless statement is similar to an if statement, but the body of the if statement is always executed _unless_ the condition is true. That is, the body is executed if and only if the condition is false. 

## 2.9.3 Switch statement 

    switch _expression_
        [[
            case _constant_ 
                [[ _code_ ]]
                [[ break ]]
        ]]

        [[ _more cases as needed_ ]]

        [[
            default
                [[ _code_ ]]
        ]]
    end

The `switch` statement provides a few options:

1. It can have any number of cases.
2. It can break out of a case.
3. It can have a default case.

For an example: 

    grade = 'B'

    switch grade
        case 'A'
            # great! 
            break
        case 'B'
            # good job!
            break
        # you can picture the rest 
    end 

## 2.9.4. Ternary Operator

The ternary operator works exactly like it does in C:

    _condition_ ? _true expression_ : _false expression_ 

For example, 

    a = (3 == 5) ? true : false

In this example, `a` will have the value of `true` if `(3 == 5)` evaluates to `true`, otherwise `a` will have the value of false.

Morphing occurs on each potential value of the ternary operator. If you were to do the following expression:

    a = true ? 3 : 5.0 

It would compile down to

    a = true ? 3.0 : 5.0

As the false component of the expression has a higher type precedence than the left, so the left side's value is morphed to match the type of the right.

The types must be compatible, however. You can not mix, say, arrays and numbers.

    a = true ? [0, 1, 2] : 5.03     # this is invalid! 

## 2.10. Functions 

    def _functionName_ ( [[ _arg1_ [[, _arg2_ ]]* [[, ...]] ]] ) [ -> _returnType_ ]
        [[ _code_ ]]
        [[ return [[ _expression_ ]] ]]
    end

The syntax for a function here may be confusing here, but all it states is that:

1. A function must have a name.
2. A function can have zero or more arguments
3. The last argument can be ..., indicating that it uses a variable amount of arguments.
4. A function can have a return statement at any point, which can return an expression.
5. A function can provide a return type. It is optional as the return type is induced from the return statements.

The arguments for a function can just be a variable name. If this is the case, generics are employed. Otherwise, if you provide an argument with a type, then the function is not generic and the types of the parameters will not change. 

Calling a function is very easy: 

    _functionName_ ( _argList_ )

Functions can also be nested in Orange.

    def foo()
        def bar()
            return 1
        end

        return bar()
    end

    foo() 

Note that with nested functions, we don't have access to `bar` from the global scope!

## 2.10.1 Generics 

I'm going to provide an example for this entire section:

    def add(a, b)
        return a + b
    end

When you call this function with two ints, `add(3, 5)`, a copy of `add` called `addll` is created internally. It has the same code with the proper types being set. The copy will only be created once for the number of arguments passed. That is to say, there will never be more than one `addll` created, but there can be an `addll` and an `addFl`. See Name Mangling for how these names are determined 

Not all of the parameters have to be generic for it to be a generic function. For example, 

    def add(a, int b) 
        return a + b
    end 

Is still a generic function. Calling `add(3, 5)` and `add(3.0, 5)` will create the functions `addll` and `addFl` respectively.

This contrasts from a non-generic function: 

    def add(int a, int b) 
        return a + b
    end

No copies of this function will be made since none of the parameters are generic. 

## 2.10.2 Name Mangling 

The types of arguments are internally appended to the end of the function on creation. This is never exposed to the programmer. Name mangling starts with the base function name, and then appending a letter for each of the parameter types.

- If the parameter type is a 1-bit integer, `T` is appended.
- If the parameter type is an int8, `b` is appended. `B` is appended for uint8.
- `s` is appended for int16, `S` for uint16.
- `i` is appended for int32, `I` for uint32.
- `l` is appended for int64, `L` for uint64.
- `f` is appended for floats, `F` for doubles.
- `?` will be appended for any unknown type; this will only appear in compiler bugs.

Additionally, a `p` is appended for each pointer and array dimension. 

For example, `int*` would be `lp`. `int[5]` would be `lp`, as well. Likewise, `int[5][3]` would be `lpp` and `int*[5][3]` would be `lppp`. 

## 2.10.3 Arrays in Functions 

Arrays in functions, whether explicitly declared as a pointer `*` or array `[]`, will be treated as pointers. This is so they can be passed by reference. The downfall to this is `sizeof` will not return the size of the array including elements inside of a function; instead of will just return the size of the pointer.

## 2.10.4 External Functions

Orange links against libc by default, so you can add an external reference to any C function contained in that library.

`extern _return type_ _function name_(_param list_)` 

When trying to access an external function, you must declare the type for each parameter. For `printf`, this means:

``` 
# OK
extern int32 printf(char* str, ...)

# BAD - Won't compile!
extern int32 printf(s, ...)

# Also bad - invalid syntax
extern printf(char* str, ...) -> int32
```

## 2.11. Pointers

Orange has C-style pointer support. Using `&` on a variable will return a pointer to that variable's type, equal to its location in memory. Using `*` on a variable will modify the value at that memory location. 

For example:

    a = 5
    b = &a  # b has the type of (int*)
    *b = 6
    # a == 6 

If you wanted to declare b explicitly, you could've declared it as `int* b` (or `int *b` or `int * b`, for that matter).

As stated in the section for arrays, arrays are essentially pointers in Orange and can be used as such:

    a = [0...5]
    *a = 5 # a == [5, 1, 2, 3, 4, 5]

## 2.12. Classes

    class _className_ [from _parentClass_] [implements _interfaces_]
        [[ [[ static ]] [[ private | public | protected ]] __variable__ ]] *
        [[ [[ static ]] [[ private | public | protected ]] __function__ ]] *
    end

Classes have confusing syntax like functions, but the idea behind them is simple:
1. A class can have a list of variables, which can be static (e.g., they are class variables, not instance variables)
2. These variables can be private (e.g., can only be accessed by this class), protected (e.g., can only be accessed by this class or child classes), or public (e.g., can be accessed by anybody/anything).
3. A class can have a list of functions, which have the same accessor levels as variables do. 
4. A class can inherit from a parent class using `from`. By default, with the standard library, evey class inherits from `Object`. 
5. A classs can implement any interface using `implements`. 

The constructor function for the class is the class' name.

By default, the accessor level is `public`.

When declaring a variable, a type must be given. If you do not wish to give a type and have the morphing engine figure it out, let the type be `id`.

Here is an example of a class:

    class Person
        protected id name, age 

        def canDrink()
            return this.age >= 21
        end

        def Person(name, age)
            this.name = name
            this.age = age
        end
    end

    class Cat from Person
        def canDrink()
            return false
        end

        def Cat(name, age)
            super(name, age)
        end
    end

    charlie = Person("Charlie Realperson", 22)
    # charlie.canDrink() == true 

    pickles = Cat("Pickles Realcat", 8)
    # rationally, pickles.canDrink() == false

Note that `Cat` called `super` in its constructor; it was accessing the `super` class, `Person`. 

The `Cat` constructor here is optional: it was only included to demonstrate using the `super` class.

Members can be accessed by using `this._member_` or `@_member_`. For example, in the example above, `this.name` and `@name` are equivalent. 

## 2.13. Enum

Enums are a list of named _static_ values. 

    enum _Enum Name_
        [_NAME_ [ = _VALUE_]]+
    end

Enums must have at least one name assigned to them. You don't have to give them values; values will start at 0. Each subsequent automatically-assigned value will be equal to the previous value (automatically assigned or otherwise) + 1. 

For example,

    enum MyEnum
        A           # MyEnum.A == 0 
        B           # MyEnum.B == 1 
        C = 5       # MyEnum.C == 5
        D           # MyEnum.D == 6 
        E           # MyEnum.E == 7
    end 

An enum's members can be accessed with `_ENUM NAME_._ENUM VALUE_`. For example, in the previous example, `MyEnum.A` would access `A` in `MyEnum`. 

Enums can only have numbers that are integers; floats and doubles are not supported. 

## 2.14. Modules

Once your code starts getting a bit long, you'll need modules to separate code into its own pieces. You can insert `package __packageName__` in your file to indicate that it's part of a package. Then, you can use `import __packageName__` in other files to include it. See section 4.4 to know how this comes together on the compiler side. 

Example:

`mymath.or`:

    package my.math 

    def add(a, b)
        return a + b
    end 

`main.or`:

    import my.math
    return add(5, 3) # program returns 8

When `importing` a package, all of the code inside of that package will be executed. 

In the example above, we were creating a main program and the types of `add` were resolved. However, generics are handled differently while creating a library, since their types can't be resolved after compilation. By default, they will be resolved to take `Object` from the standard library as parameters, and use operator overloading to resolve all of the code. This has a computational overhead, so you may instead want to `export` some types to be available.  

When you `export` types of a function, you're essentially forcing the generic clone to be created. For example, if we added the following code to `mymath.or`:

    export add(uint64, uint64)
    export add(double, double)

This will export two versions of `add`, one which takes two `uint64` as parameters and another which takes two `double`s as parameters. 

## 2.15. Preprocessor macros

There is two planned preprocessor macros for Orange: `@ifdef __CONSTANT__` and `@endif`. 

`@ifdef __CONSTANT__` is used to conditionally compile code. For example:

    @ifdef Windows
        # you're on windows
    @endif 

    @ifdef Mac
        # you're on mac
    @endif 

However, it should be noted that since the standard library is intended to be cross-platform, there is no real use for preprocessor macros outside from low-level development.

## 2.16. Inline assembly

Inline assembly can be accomplished with `$`. It is created with GAS syntax. For example:

`$xor %rax, %rax`

You can also use variables with `@`. 

`$mov @myAge, %rax`

or 

`$mov %rax, @myAge`

The overall syntax is:

`$ _assembly_ : clobbers`

## 2.17. Exceptions

Orange has exception support, but has a dependency on the standard library. See the standard library section 3.10 for more details. 

However, on the core level, exceptions can be used like this:

    try 
        [[ _code_ ]]
    catch [[ _exceptionVar_ ]]
        [[ _code_ ]]
    end

You can also have a `finally` block:

    try 
        [[ _code_ ]]
    catch [[ _exceptionVar_ ]]
        [[ _code_ ]]
    finally 
        [[ _code_ ]]
    end

`finally` blocks will execute after the `try` and `catch` block, regardless of whether or not an exception is thrown. 

You can throw an exception simply as well:

`throw _your exception_`

## 2.18. Operator overloading. 

The following operators can be overloaded: `+`, `-`, `/`, `*`, `==`, `.`. 

An operator overload is similar to a function, but instead of `def`, you use `operator`, and instead of a function name, you use the operator. From there, the parameters are LHS and RHS to denote the left-hand side of the operator and the right-hand side, respectively. 

With operator overloading, generics can't be used; each parameter requires a type. 

Note that with `.`, there is no `lhs` and `rhs` parameters. Instead, it's replaced with `name`, which is the name of the member trying to be accessed. 

Example:

    class Person
        id name, age 

        operator +(Person lhs, Person rhs) 
            return Person("Some baby", 0)
        end

        def Person(name, age)
            me.name = name
            me.age = age
        end
    end

    bob = Person("Bob Person", 32)
    alice = Person("Alice Person", 33)

    baby = bob + alice

## 3. Compiler 

TBD 