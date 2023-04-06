# Matlab

### Syntax and Semantics

###### <ins>Datatypes </ins>

+ int8/int16/int32/int64 - Specify byte size when creating integer. Can also specify signed/unsigned with "u".
+ Single/Double - Floating point types with different precision levels.
+ logical - Matlab's version of bool. 1 = True, 0 = False.
+ char - Typical char, denoted by ' '.
+ String - Typical string, denoted by " ".

https://www.tutorialspoint.com/matlab/matlab_data_types.htm

###### <ins>Operators </ins>

Arithmetic:

+ Addition: A + B
+ Subtraction: A - B
+ Multiplication: A * B
+ Division: A / B
+ Power; A^B
+ Matrix transpose: A'

Comparison:

+ </> less than/greater than
+ == Equal to
+ ~= Not Equal

https://www.tutorialspoint.com/matlab/matlab_operators.htm

###### <ins>Functions </ins>

Functions in Matlab are declared with the "Function" keyword and must have an "end" keyword after their last line.

```Matlab

function avg = calcAvg(x)
    avg = sum(x(:))/nume1(x);
end

```
https://www.mathworks.com/help/matlab/ref/function.html

###### <ins>Input/Output </ins>

In Matlab, any statement can be a display statement by not adding a semicolon.

```Matlab
a = 5;
a %Output:5

```

However, it's good practice to use an output function such as disp().

```Matlab
a = 5;
disp(a); %Output:5

```

Files can be read using multiple different functions.

```Matlab
fread('file'); %Standard read full file as text
readaslines('file'); %Turns each file line into a matrix element of strings.
readtable('file.csv'); %Turns csv/xls file into a table object. Uses the first row as identifiers as default and makes data into a table object.

```

https://www.mathworks.com/help/matlab/file-operations.html

###### <ins>Conditionals </ins>

All Matlab if blocks must have a corresponding "end" statement and all conditionals related to the if statement must be before the "end" keyword.

```Matlab

if (a == 1)
%do this

elseif (a == 2)
%do that

else
%do this then that

end
```

https://www.tutorialspoint.com/matlab/matlab_decisions.htm

### Data Structures and Libraries

###### <ins>Matrices </ins>

Typical arrays are not present within Matlab, instead, 1-dimensional arrays are vectors, and multi-dimensional arrays are matrices.

```Matlab

a = [1 2 3 4 5]; %Create 1x5 vector 
disp(a(2)); %2

a = [ 1 2 3 4 5; 2 3 4 5 6; 3 4 5 6 7; 4 5 6 7 8]; %Create 4x5 Matrix
disp(a(2,5)); %6

a = double.empty(); %Creates empty matrix with type double

```

If you want to access all elements of a row or column use the symbol ":".

```Matlab
a = [ 1 2 3 4 5; 2 3 4 5 6; 3 4 5 6 7; 4 5 6 7 8];
disp(a(:,4); %4,5,6,7

```

Some useful matrix functions:

```Matlab
size(a); %Number of elements in a
unique(a); %Returns the array without duplicates
a(index) = []; %Remove element from array

```

https://www.tutorialspoint.com/matlab/matlab_vectors.htm

https://www.tutorialspoint.com/matlab/matlab_matrics.htm

###### <ins>Loops </ins>

Loops in Matlab must begin with the keyword "for" or "while" and end with the keyword "end". For loops can begin with an integer declaration and can have their max value set using a ":".

```Matlab
for i=1:size(a)

disp(a(i)); %Display every element in a

end
```

https://www.tutorialspoint.com/matlab/matlab_loops.htm

###### <ins>Plots </ins>

Matlab has many graph functions that allow you to plot values on multiple figures which can each contain multiple different plots.

```Matlab

plot(x,y);
title('My Graph');
xlabel('My X axis');
ylabel('My y axis');
lines = ['My Line'];
legend(lines);
```

https://www.mathworks.com/help/matlab/ref/plot.html

###### <ins>Libraries </ins>

https://www.mathworks.com/help/simulink/slref/librarybrowser.html

### Supported Paradigms

###### <ins>Procedural Programming </ins>

Matlab is mainly used as a procedural programming language in which the user defines a series of steps for the computer to execute. This is usually done by declaring variables with data and calling functions on these variables to achieve a desired result. Your program will typically have a series of functions in which data is manipulated through various operations.

###### <ins>Object Oriented Programming </ins>

Matlab features full support for creating classes and objects that can be used to organize data and solve problems in typical object-oriented ways. Objects can be created with properties and each has its own unique methods which can be called. This can be used to reduce complexity and redundancy in programs. There is also full support for overloading functions and methods for objects like any other object-oriented language.

https://www.mathworks.com/help/matlab/matlab_oop/why-use-object-oriented-design.html

### Under the hood

Matlab is primarily a programming language that is designed to be used with the context of math in science in mind. Typical Matlab files are not compiled but instead are just interpreted directly from the source file after removing whitespace and redundant text. Matlab has support for interfacing with a variety of other programming languages such as Java, C++, Python, Fortran, and others. This makes it one of the most versatile languages for easy support to reuse code in other languages. 

https://www.mathworks.com/help/matlab/external-language-interfaces.html

### Reflection

Matlab's many unique functions dedicated to math, science, and engineering make it a very convenient language to learn. Its relatively simple syntax combined with vast documentation makes it a great and easy language to learn with lots of pre-defined functions that allow you to make the most of what the language was designed for. Few other languages allow the user such ease of access to so many math functions that allow you to seamlessly plot graphs, create charts, and compare data. Since it already interfaces well with many modern programming languages, Matlab serves as a very useful language that can be used by any programmer to easily fulfill their math/science related needs in whatever language they wish.