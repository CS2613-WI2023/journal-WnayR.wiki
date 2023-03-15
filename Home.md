# Welcome to Ryan's wiki!

# __JavaScript__
### Syntax and Semantics:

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

To print the toString we have to concatenate an empty string with it 

    employee E;
    console.log("" + E); //prints employee info
###### <ins>Commenting</ins>

Commenting is very similar to Java

    //This is a comment 
    /*
    This is 
    a multiline comment
    */

###### <ins>Output/Input</ins>

Standard Output Example

    console.log("Hello, I am being output");

Input Example(using prompt-sync)

    const prompt = require("prompt-sync")({ sigint: true});

    const passage = prompt("Input a passage: "); //message is printed then user is prompted for input

So if the user enters "Hello World", passage will be equal to "Hello World"

### Data Structures and Libraries:

###### <ins>Primitive Data Types</ins>

+ Boolean
    - Standard true/false
+ Number
    - Similar to floating point from other languages, can be formatted using .toFixed(# of decimal places)
+ BigInt
    - Created by adding an 'n' postfix to a number, can only store integers values but to a very high range
+ String
    - JavaScript strings are immutable, can only modify using the (+) operator or concat()

###### <ins>Arrays</ins>

There are multiple different ways to declare an array in JavaScript

    const colors = ["Blue", "Yellow", "Red"];

    let numbers = []; //declare an empty array and then add elements dynamically
    numbers.push(1);
    numbers.push(2);
    numbers.push(3);

Accessing Array Elements

    const colors = ["Blue", "Yellow", "Red"];
    console.log(colors[0]); //Blue

Useful Array Functions

    colors.length //returns number of elements in array
    colors.sort() //sorts the array based on numeric value or passed in algorithm
    colors.includes("Green") //false, checks to see if element is in array

###### <ins>Strings to Arrays</ins>

Any String can be turned into an array of strings using the Split() function.

    s = "Hello my name is Ryan."
    splittedS = s.split(" "); //split the string based on a delimiter such as " ", "\n", ",", "/(\s+)/"(split on any whitespace)
    splittedS == ["Hello", "my", "name", "is", Ryan."]

##### <ins>Libraries</ins>

Common JavaScript Libraries

+ jQuery library
+ React library
+ D3.js library
+ Underscore library
+ Lodash library
+ Algolia Places library

### Supported Paradigms:

##### <ins>Object-Oriented Programming</ins>

JavaScript fully supports object-oriented programming. Classes can be created and used as objects within other classes that each have their own variables and methods.

##### <ins>Inheritance</ins>

As an extension to object-oriented programming, JavaScript allows you to inherit parent classes into child classes that use the variables and methods of the parent.

    class Horse {
    constructor(name, age, costToRent, saddle) {
        this.name = name;
        this.age = age;
        this.costToRent = costToRent;
        this.saddle = saddle;
    }

    class RaceHorse extends Horse {
    constructor(name, age, costToRent, saddle) {
        super(name, age, costToRent, saddle);
        this.racesWon = 0;
    }

##### <ins>Asynchronous Programming</ins>

JavaScript has multiple functions that allow you to execute code in a pre-specified order rather than typical line-by-line programming.

    async function Haircut(name, duration) {

        let promise = new Promise()

        let result = await promise;

    }

Defining a function with the keyword 'async' allows you to use the await function on created promises where you can specify when you want the code to be executed.

##### <ins>Functional Programming</ins>

JavaScript is able to adequately utilize functional programming like any other programming language. It is very simple to organize your code into a series of functions that you can pass in parameters to. These parameters can then be used to return variables created by the function, recurse through the function or call other functions within the first function call.

### Under the Hood:  

JavaScript is unique in the fact that it is an interpreted language, not a compiled language. The syntax is fairly similar to Java and C++, however, instead of using a compiler like those languages, it instead is interpreted through a browser and is then run. This makes JavaScript a scripting language that uses programming language elements. Its similar syntax to Java and C++ combined with its usability with any standard web browser make it stand out among other atypical scripting or programming languages. Since it is primarily a scripting language this gives it access to use thousands of 3rd party or browser API's that allow you to integrate a vast supply of different features.

###### <ins>References</ins>

+ https://www.w3schools.com/js/js_variables.asp
+ https://www.w3schools.com/js/js_arrays.asp
+ https://www.w3schools.com/js/js_strings.asp
+ https://www.w3schools.com/js/js_asynchronous.asp
+ https://kinsta.com/blog/javascript-libraries/
+ https://developer.mozilla.org/en-US/docs/Learn/JavaScript/First_steps/What_is_JavaScript
+ https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures

# Racket