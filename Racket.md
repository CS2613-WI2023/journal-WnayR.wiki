# Racket

### Syntax and Semantics:

###### <ins>Datatypes </ins>

The main datatypes in Racket consist of:

+ Number - Can be either an integer or a float
+ Boolean - True/False represented as #t or #f
+ Char - Single character
+ String - Array of characters

https://docs.racket-lang.org/plait/Types.html#%28form._%28%28lib._plait%2Fmain..rkt%29._.Symbol%29%29

###### <ins>Number Arithmetic </ins>

Arithmetic is formatted like [(operator) x y] = x (operator) y

Examples:

+ Addition: (+ 10 5) = 15
+ Subtraction: (- 10 5) = 5
+ Multiplication: (* 10 5) = 50
+ Division: (/ 10 5) = 2
+ Exponent: (expt 10 5) = 100,000
+ Modulo: (modulo 10 5) = 0

https://learnxinyminutes.com/docs/racket/

###### <ins>Strings </ins>

Strings function similarly to most other languages where they can be treated as a list of chars and various operations can be performed on them.

+ (string-ref "Hello" 0) = H
+ (string-append "Hello" "World" = "Hello World"
+ (string=? "Hello" "Hello") = #t
+ (string=? "Hello" "World") = #f

https://docs.racket-lang.org/reference/strings.html

###### <ins>Functions</ins>

Racket functions are formatted as:

    (define (function_name parameter1 parameter2)
        (function body))

A function is called by:

    (function_name value1 value2)

All functions must begin with the "define" keyword there is no return statement or return type for each function. Instead, the returned value is the result of the last statement executed in the function before the function finishes.

### Data Structures and Libraries:

###### <ins>Lists</ins>

Lists are the primary way of storing multiple values within Racket. 

List creation:

    (List 1 2 3 4) = '(1 2 3 4)

List functions:

    (first list) = 1 ;returns first item in list
    (rest list) = '(2 3 4) ;returns all items in the list besides the first 
    (length list) = 4 ;returns length of list
    (list-ref list 3) = 3 ;returns value at index in list
    (append list (list 5 6) = '(1 2 3 4 5 6) ;adds values to end of list

https://docs.racket-lang.org/reference/pairs.html#%28def._%28%28lib._racket%2Fprivate%2Fbase..rkt%29._member%29%29

###### <ins>Conditionals</ins>

Basic if statement:

    (if (statement is true)) execute code

Keyword "cond" must be used for multiple related if statements

    (cond 
        [(empty? list) #f]
        [(else (do something))])) 

###### <ins>Loops</ins>    

There is no support for loops in the base version of racket, however, one can be made using recursion instead.

    (define (loop i)
        (cond
        [if (= i 10) empty]
        [else (perform action) (loop (+ i 1))]))



### Supported Paradigms

###### <ins>Functional Programming</ins>

Racket is able to support all the elements of functional programming despite how simple it initially seems. Functions supported multiple parameters and can accept lists as parameters. Functions are able to return any type of values and functions can be used as parameters of other functions to be able to any type of recursion. 

###### <ins>Language Oriented Programming</ins>

Racket allows programmers to add sub-languages to the existing Racket language. This allows Racket to be very easy to extend where developers can create their own features for the racket architecture. This allows Racket to be the best in class for designing languages that correspond to the developer's needs while keeping precision and minimum notation.

https://beautifulracket.com/appendix/why-lop-why-racket.html

###### <ins>Object Oriented Programming</ins>

If using the Racket/class library Racket can be used as a full Object Oriented Language. Objects can be created that can have their own methods just like any other Object Oriented Language. There is also full support for inheritance, overriding, and augmenting making Racket suitable for just about any Object Oriented Program.

https://docs.racket-lang.org/reference/mzlib_class.html