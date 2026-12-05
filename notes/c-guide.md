## Keywords

The following list shows the reserved words in C. These reserved words may not be used as constants, variables, or any other identifier names.

- auto
- else
- long
- switch
- break
- enum
- register
- typedef
- case
- extern
- return
- union
- char
- float
- short
- unsigned
- const
- for
- signed
- void
- continue
- goto
- sizeof
- volatile
- default
- if
- static
- while
- do
- int
- struct
- _Packed
- double			

---

## Integer Types

The following table provides details of standard integer types, including their storage sizes and value ranges.

| Type | Storage Size | Value Range |
| ---- | ------------ | ----------- |
| char | 1 byte	| -128 to 127 or 0 to 255 |
| unsigned char | 1 byte | 0 to 255 |
| signed char | 1 byte | -128 to 127 |
| int | 2 or 4 bytes | -32,768 to 32,767 or -2,147,483,648 to 2,147,483,647 |
| unsigned int | 2 or 4 bytes | 0 to 65,535 or 0 to 4,294,967,295 |
| short | 2 bytes | -32,768 to 32,767 |
| unsigned short | 2 bytes | 0 to 65,535 |
| long | 8 bytes | -9223372036854775808 to 9223372036854775807 |
| unsigned long | 8 bytes | 0 to 18446744073709551615 |

---

## Floating-Point Types

The following table provides the details of standard floating-point types with storage sizes, value ranges and their precision.

| Type | Storage Size | Value Range | Precision |
| ---- | ------------ | ----------- | --------- |
| float | 4 byte | 1.2E-38 to 3.4E+38 | 6 decimal places |
| double | 8 byte | 2.3E-308 to 1.7E+308 | 15 decimal places | 
| long double | 10 byte | 3.4E-4932 to 1.1E+4932 | 19 decimal places |

---

## C Variables

Type & Description

1. **char** - Typically a single octet(one byte). This is an integer type.
2. **int** - The most natural size of integer for the machine.
3. **float** - A single-precision floating-point value.
4. **double** - A double-precision floating-point value.
5. **void** - Represents the absence of type.

---

## Formatting types

| Name | Type | Format | Storage Size |
| ---- | ---- | ------ | ------------ | 
| character | char | %c | 8 bits |
| integer | int | %d ou %i | 32 bits |
| float point | float | %f ou %.(x)f | 64 bits | 

There is no difference between the %i and %d format specifiers for “printf”. %d and %i behavior is different in “scanf” %d assume base 10 while %i auto detects the base. Therefore, both specifiers behave differently when used with an input specifier. So, 012 would be 10 with %i but 12 with %d.

- %d takes an integer value as a signed decimal integer; i.e., it takes negative values along with positive values, but values should be in decimal; otherwise, it will print garbage values.
- %i takes an integer value as a decimal, hexadecimal, or octal type.

To enter a value in hexadecimal format, precede it with “0x”; for octal, precede it with “0”.

*A couple more formatting types:*

- **%s** string (sequence of characters); must be enclosed in double quotation marks ("")
- **%Xs** string with a minimum length of X characters, padded on the left with blank spaces (right-aligns the string)
- **%X.Yf** decimal number formatted with a minimum of X digits and Y decimal places (blank spaces added on the left)
- **%-Xs** string with a minimum length of X characters, padded on the right with blank spaces (left-aligns the string)
- **%-X.Yf** decimal number formatted with a minimum of X digits and Y decimal places (blank spaces added on the right)
- **%Xd** integer with a minimum of X digits, padded on the left with blank spaces (for missing digits)
- **%-Xd** integer with a minimum of X digits, padded on the right with blank spaces (for missing digits)
- **%0Xd** integer with a minimum of X digits, padded on the left with zeros

*Here, you have a list of such escape sequence codes:*

| Escape sequence | Meaning |
| --------------- | ------- |
| \\ | \character |
| \' | ' character |
| \" | " character |
| \? | ? character |
| \a | Alert or bell |
| \b | Backspace |
| \f | Form feed |
| \n | Newline |
| \r | Carriage return |
| \t | Horizontal tab |
| \v | Vertical tab |
| \ooo |  Octal number of one to three digits |
| \xhhh | . . . Hexadecimal number of one or more digits |
| \xyz | character from the ASCII table corresponding to the numeric value xyz in octal |

---

## Variable Setup Example

```
extern int a, b;    // Variable declaration

int a, b;           // Variable definition

  	a = 10;         // Actual initialization
  	b = 20;
```

---

## Defining Constants

There are two simple ways in C to define constants:

1. Using the `#define` preprocessor.
2. Using the `const` keyword.

---

## Functions in C

As always, a function is a module of code that takes information in (referring to that information with local symbolic names called parameters), does some computation, and (usually) returns a new piece of information based on the parameter information. In C, all functions must be written to return a specific TYPE of information and to take in specific types of data (parameters). This information is communicated to the compiler via a function prototype.

*Here is the syntax for the function declaration or Prototype:*

`RETURN_TYPE name_of_function ( PARAMETER_TYPE name_of_param,PARAMETER_TYPE name_of_param, etc);`

---

## The Main Function

In C, the "main" function is treated the same as every function; it has a return type (and in some cases accepts inputs via parameters). The only difference is that the operating system "calls" the main function when the user runs the program. Thus, the main function is always the **first code executed** when a program starts.

```
	 int       // the type/indicator of the main function will usually return 0 if successful

	 main()    // this is the name, in this case: main,  without parameters

	 { 
	           // this is the body of the function (lots of code can go here) 
	 } 
```

---

## Parameters in C functions

A Parameter is the symbolic name for "data" that goes into a function. There are two ways to pass parameters in C: Pass by Value, Pass by Reference.

Pass by Value: Pass by Value means that a copy of the data is made and stored by way of the name of the parameter. Any changes to the parameter have NO effect on data in the calling function.

Pass by Reference: A reference parameter "refers" to the original data in the calling function. Thus, any changes made to the parameter are ALSO MADE TO THE ORIGINAL variable.

There are two ways to make a pass-by-reference parameter:

1. **Arrays:** Arrays are always passed by reference in C. Any change made to the parameter containing the array will change the value of the original array.
2. **The ampersand used in the function prototype:** function ( & parameter_name ). To make a normal parameter into a pass-by-reference parameter, we use the "& param" notation. The ampersand (&) is the syntax to tell C that any changes made to the parameter also modify the original variable containing the data.

---

## Storage Classes

A storage class defines the scope (visibility) and lifetime of variables and/or functions within a C Program. They precede the type that they modify. We have four different storage classes in a C program:

- **auto** The auto storage class is the default storage class for all local variables.
- **register** The register storage class is used to define local variables that should be stored in a register instead of RAM. This means that the variable has a maximum size equal to the register size (usually one word) and can't have the unary '&' operator applied to it (as it does not have a memory location).
- **static** The static storage class instructs the compiler to keep a local variable in existence during the lifetime of the program instead of creating and destroying it each time it comes into and goes out of scope. Therefore, making local variables static allows them to maintain their values between function calls.
- **extern** The extern storage class is used to give a reference to a global variable that is visible to ALL the program files. When you use 'extern', the variable cannot be initialized; however, it points the variable name to a storage location defined elsewhere.

---

## Loops

### while

A while loop in C programming repeatedly executes a target statement as long as a given condition is true. The syntax of a while loop in the C programming language is:

```
while(condition)
{
statement(s);
}
```

### for

A for loop is a repetition control structure that allows you to efficiently write a loop that needs to execute a specific number of times. The syntax of a for loop in the C programming language is:

```
for (init; check_condition; increment) 
{
statement(s); //Do something
}
```

### do...while

Unlike for and while loops, which test the loop condition at the top, the do...while loop in C checks its condition at the bottom. A do...while loop is similar to a while loop, except that it is guaranteed to execute at least once. The syntax of a do...while loop in the C programming language is: 

```
do
{
statement(s);
}
while( condition );
```

### Nested loops

C programming allows us to use one loop inside another loop. For example, a `for` loop can be inside a `while` loop or vice versa.
