# Welcome to Ryan's wiki!

# __JavaScript__
### <ins>Syntax and Semantics:</ins>

###### <ins>Variables </ins>

There are many different ways to declare variables within JS.

    i = 0;
    let i = 0;
    var i = 0;
    const i = 0;

Note that a keyword does not need to be specified for any type of declaration, however, it is good practice to use either let, var, or const. 

+ const - Creates a variable that is constant and cannot be changed.
+ let - Creates a variable that can be changed and is limited to the scope of a block statement.
+ var - Creates a variable that can be changed and is limited to the function it is declared(or globally if not in any function).

It is also not required to specify the variable type of any declared variable as the variable will assume the type of whatever value it is passed.

###### <ins>Functions</ins>

    function Translate(input, lan) {
        return translatedText;
    }

Functions in JavaScript must all begin with the 'function' identifier. No return type needs to be specified just like for variables.

###### <ins>Classes</ins>

    class Horse {
        constructor(name, age, costToRent, saddle) {
            this.name = name;
            this.age = age;
            this.costToRent = costToRent;
            this.saddle = saddle;
        }

        getName() {
            return this.name;
        }
    }

Classes in JavaScript are slightly different than in Java. 
+ A separate constructor function must be declared for initializing 
+ All methods relating to the function must be within the {} curly braces for the class.
+ All references to object variables must be prefixed with "this." 

Also, note that the toString method must be declared __outside__ of the class braces as such:

    Employee.prototype.toString = function() {
        return "Employee Info";
    }
###### <ins>Commenting</ins>

Commenting is very similar to Java

    //This is a comment 
    /*
    This is 
    a multiline comment
    */

###<ins>Data Structures and Libraries:</ins>

