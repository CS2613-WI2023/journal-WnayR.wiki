### Syntax and Semantics:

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

###### <ins>Input/Output </ins>

