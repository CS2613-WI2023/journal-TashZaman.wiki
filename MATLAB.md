# MATLAB Journal


## **Syntax & Semantics**
### Operators

Basic operations can be broken down into a few sub-components: Arithmetic, Comparative, Bitwise, and Assignment.

**Here are some examples of assignment operators:**

Assign: ```x = 5;```

Once a variable is defined, we can set it to something else: ```x = 7;``` 

**Here are some examples of arithmetic operators:**

addition: ```x = 7; y = 5; z = x + y;```

multiplication: ```x = 7; y = 5; z = x * y;``` 

division: ```x = 10; y = 5; z = x / y;```

subtraction: ```x = 7; y = 5; z = x - y;```
 
and modulus: ```x = 7; y = 5; z = mod(x, y);```

**Here are some examples of comparative operators:**

compare: ```x = 5; y = 5; if(x == y) disp("true"); end```

greater/less than: ```x = 5; y = 2; if(x > 2) disp("true"); end``` 

greater/less than or equal to: ```x = 0; y = 0; if(x >= y) disp("true"); end```

**Here are some examples of bitwise operators:**

AND: ```x = 5; y = 5; z = x bitand y;```

OR: ```x = 5; y = 0; z = x bitor y;``` 

Shift: ```x = 0; y = 1; z = x bitshift y;```

XOR: ```x = 5; y = 5; z = x bitxor y;```

reference: 
<br>
[Bitwise-Operators](https://www.mathworks.com/help/matlab/bit-wise-operations.html)

[Arithmetic-Operators](https://www.mathworks.com/help/matlab/arithmetic-operators.html?s_tid=CRUX_lftnav)

[Conditionals](https://www.mathworks.com/help/matlab/relational-operators.html?s_tid=CRUX_lftnav)


### Code Execution

Programs should always be named as a .m file so that they can be interpreted and run via the MATLAB Command Window. MATLAB files are interpreted and run via the MATLAB GUI by pressing the Run button at the top of the GUI.

![MATLAB GUI](https://lh6.googleusercontent.com/-sF4xG3kN_y8/UiRpLZ9gLYI/AAAAAAAAA8Y/gun-0mzcFac/s400/runMATLAB2.png)

### Variable Declaration

In MATLAB, variables do not have to be defined with a specific type. The MATLAB interpreter will interpret the variable based on what it is being set to. Semi-colons are not required for compilation in MATLAB; in fact, not including a semi-colon will output the result of a statement to the Command Window. To avoid accidentally outputting to the Command Window, it is best practice in MATLAB to put a semi-colon at the end of a statement. Other than that, variables can be easily declared by using the '=' operation.

Here is a practical example of using a variable type:

```jsx

x = 5.71;
A = [1 2 3; 4 5 6; 7 8 9];
I = besseli(x,A);
C = {A A A};
```

reference: [Declarations](https://www.mathworks.com/help/matlab/matlab_env/create-and-edit-variables.html)
### Miscellaneous

Single lines of code can be commented on using "%":
```% Hello I am Tash```

Multi-line comments can be done like this:
```jsx
%{ My name is Tash
This is my Racket journal %}
```

Racket does not require semi-colons to function.

Like Racket and JavaScript, MATLAB does not require indentation. All whitespace will be ignored during compilation but proper indentation does make the code more legible.

references: 
<br>
[Comments](https://www.mathworks.com/help/matlab/matlab_prog/comments.html)

## Data Structures and Libraries

There are many data structures and libraries available for use in MATLAB. I will list just a couple of important ones.

### Arrays

In MATLAB, arrays are indexed a bit differently as they start at 1 instead of 0. We can define an empty array like so: ```array = [];```. Once an array has been declared, we can perform different operations on it. When performing an operation on an array, we use round brackets which can be seen in this demonstration: ```array = [array, [1, 2, 3, 4]]; array = array(:, 2);```. In this example, the already declared array has "1, 2, 3, 4" appended to it and then the array variable gets set to the second element in the array which is 2. 

Here is an example of different arrays that can be created:

```
disp('Create an array with four elements in a single row:')
disp('>> a = [1 2 3 4]')
a = [1 2 3 4]

disp('Create an array with four elements in a single column:')
disp('>> a = [1; 2; 3; 4]')
a = [1; 2; 3; 4]

disp('Create a matrix with three rows and three columns:')
disp('>> a = [1 2 3; 4 5 6; 7 8 9]')
a = [1 2 3; 4 5 6; 7 8 9]

disp('Create an array that starts at 1, ends at 9, with each element separated by 2:')
disp('>> x = 1:2:9')
x = 1:2:9

disp('Create a 1-by-5 matrix of 0''s:')
disp('>> z = zeros(1, 5)')
z = zeros(1, 5)
```

reference: 
<br>
[Arrays](https://www.mathworks.com/help/matlabmobile/ug/creating-matrices-and-arrays.html)

### Cell Arrays

Another type of array available in MATLAB is called a cell array. These are declared exactly like regular arrays except that they are denoted with "{}" brackets instead of "[]" brackets. The interesting thing about cell arrays is that their elements are explicitly of type String. Cell arrays are usually encountered when parsing through text-based or alphanumeric datasets.


Here is an example of cell array:

```
c = {42, rand(5), "abcd"}

```

Even though some elements are not of type String in the cell array, they will automatically be converted to Strings.

### Type Conversions

MATLAB is interesting because variables cannot be cast or modified as traditionally as some other programming languages encountered. When we want to convert a variable to another type, we have to make modifications to the struct of the typing. This typically done through some built in functions which can be seen below:

```jsx

x = "Hello World";
T = table;

y = str2double(x); %This function converts a String to a double
z = str2int(x); %This function converts a String to an int

r = table2cell(T); %This function converts a Table to a Cell
e = cell2mat(r); %This function converts a cell to a matrix 

```

reference: 
<br>
[Type Conversions](https://www.mathworks.com/help/matlab/examples.html?category=data-type-conversion&s_tid=CRUX_topnav)

### Libraries

Like many other high-level programming languages, MATLAB as a wide variety of libraries that can be imported. One of the main ones that was utilized during our MATLAB assignment was the Curve Fitting Toolbox which takes in an x and y set of values and plots a line of best fit.

Here is an example of the Curve Fitting Library in action:

```jsx
Data = readmatrix('CurveData1.csv');
allX = Data(:, 1);
allY = Data(:, 2);
[numRows,numCols] = size(Data);

hold on
scatter((Data(:, 1)),(Data(:, 2)))
hold off

x1 = (Data((6 : 25), 1));
y1 = (Data((6 : 25), 2));
fit1 = fit(x1, y1, 'poly2');

hold on
p1 = plot(fit1,'--red'); 
L1 = "6-25";
hold off

legend(p1, L1);
title('Line of Best Fit');
xlabel('x-axis');
ylabel('y-axis');


```

reference: 
<br>
[Curve Fitting](https://www.mathworks.com/help/curvefit/polynomial-curve-fitting.html)

## Supported Paradigms 

### Object-Oriented

MATLAB actually does support object-oriented programming. As with all object-oriented languages, it is capable of inheritance and polymorphism. Object-oriented programming allows for less redundancy and more reusability. It is also easier to understand object-oriented code. MATLAB is not typically used for object-oriented programming because it is way more efficient in other paradigms.

Here is a quick example of object-oriented programming:

![](https://www.mathworks.com/content/mathworks/www/en/products/matlab/object-oriented-programming/_jcr_content/mainParsys/band_1981140664_copy_1348844862/mainParsys/columns/2/image_1551718569_cop.adapt.full.medium.gif/1643890200239.gif)

reference: [Object-oriented](https://www.mathworks.com/products/matlab/object-oriented-programming.html)

### Functional

MATLAB can also work well in the functional paradigm. In this paradigm, functions are considered 'pure' and are used for a desired outcome. Data should also not be changeable in this paradigm. Implementing straightforward functions allows for bugs to occur less frequently. This style also allows for more efficient refactoring since all of the functionality is broken up. Because of MATLAB's strong capability in executing mathematical equations, it is very capable of implementing this paradigm with little to no issue.


Here is an example of functional programming:

```jsx
%An "inline if", to allow the use of conditional statements inside of anonymous functions
iif = @(varargin) varargin{2*find([varargin{1:2:end}], 1, 'first')}();

%This is a function that calculates the Fibonacci sequence of a number
fib = @(n) iif(n <= 2, 1, ...                    % First two numbers
                  true,   @() fib(n-1) + fib(n-2)); % All later numbers

%This function allows us to write x(3, 4) as parent(x, 3, 4). This essentially makes "()" brackets their own function.
paren = @(x, varargin) x(varargin{:});
```

reference: [Functional Programming](https://blogs.mathworks.com/loren/2013/01/24/introduction-to-functional-programming-with-anonymous-functions-part-2/)

### Procedural

Lastly, MATLAB is exceptionally good at the procedural paradigm. The utility of any program in this paradigm is broken into multiple subroutines that operate in a sequential manner to complete a task. All of the data and functions are treated as two separate entities instead of being encapsulated in a class. The great thing about procedural programming is that it is easier to understand. It can also be easier to code in the procedural paradigm as many of the functions are designed in a methodical way.

Here is an example of the procedural approach:

```jsx
for loop = 1 : numRows

    

    Column1 = [Column1, [sqrt((testTable1(1) - tempTrain1(loop)).^2 + (testTable2(1) - tempTrain2(loop)).^2 + (testTable3(1) - tempTrain3(loop)).^2 + (testTable4(1) - tempTrain4(loop)).^2), labelArray(loop)]];
    Column2 = [Column2, [sqrt((testTable1(2) - tempTrain1(loop)).^2 + (testTable2(2) - tempTrain2(loop)).^2 + (testTable3(2) - tempTrain3(loop)).^2 + (testTable4(2) - tempTrain4(loop)).^2), labelArray(loop)]];
    
    Column3 = [Column3, [sqrt((testTable1(3) - tempTrain1(loop)).^2 + (testTable2(3) - tempTrain2(loop)).^2 + (testTable3(3) - tempTrain3(loop)).^2 + (testTable4(3) - tempTrain4(loop)).^2), labelArray(loop)]];
    Column4 = [Column4, [sqrt((testTable1(4) - tempTrain1(loop)).^2 + (testTable2(4) - tempTrain2(loop)).^2 + (testTable3(4) - tempTrain3(loop)).^2 + (testTable4(4) - tempTrain4(loop)).^2), labelArray(loop)]];

    Column5 = [Column5, [sqrt((testTable1(5) - tempTrain1(loop)).^2 + (testTable2(5) - tempTrain2(loop)).^2 + (testTable3(5) - tempTrain3(loop)).^2 + (testTable4(5) - tempTrain4(loop)).^2), labelArray(loop)]];


end

for loop = 1 : numRows

    tempArray1 = [tempArray1, strcat(Column1(loop), " ", Column1(loop + 1))];
    tempArray2 = [tempArray2, strcat(Column2(loop), " ", Column2(loop + 1))];
    tempArray3 = [tempArray3, strcat(Column3(loop), " ", Column3(loop + 1))];
    tempArray4 = [tempArray4, strcat(Column4(loop), " ", Column4(loop + 1))];
    tempArray5 = [tempArray5, strcat(Column5(loop), " ", Column5(loop + 1))];


end
```

In this example, computations are done in sequential order.

reference: [Procedural](https://www.mathworks.com/help/matlab/matlab_oop/why-use-object-oriented-design.html)

## Under-the-Hood

### Command Window

Like the Racket console, the MATLAB Command Window enables you to enter individual statements at the command line, indicated by the prompt (>>). As you in enter statements, they get interpreted and the Command Window displays the results.


Here is an example of single-line statements being executed from the Command Window:

```jsx

%Enter multiple statements in a single line:
A = magic(5),  B = ones(5) * 4.7;  C = A./B

%Result:
% A =
%     17    24     1     8    15
%     23     5     7    14    16
%      4     6    13    20    22
%     10    12    19    21     3
%     11    18    25     2     9
%
% A =
%     3.6170    5.1064    0.2128    1.7021    3.1915
%     4.8936    1.0638    1.4894    2.9787    3.4043
%     0.8511    1.2766    2.7660    4.2553    4.6809
%     2.1277    2.5532    4.0426    4.4681    0.6383
%     2.3404    3.8298    5.3191    0.4255    1.9149
```

reference: [Command Window](https://www.mathworks.com/help/matlab/ref/commandwindow.html#mw_16eef207-fa2d-4ffc-b631-09b50f92103f)

### Lisp Association

Racket is actually a compiled language, in fact, it is actually a part of the lisp family of languages. All compiled languages are converted into lower-level binary code which is readable by computers. It also has built-in functionality just like any other language even though it is a derivative of the lisp schema.

reference: [Lisp & Racket](https://beautifulracket.com/appendix/why-racket-why-lisp.html#:~:text=Racket%20is%20a%20descendant%20of,is%20a%20descendant%20of%20Lisp.&text=So%20while%20Racket%20is%20not,Racket%20means%20talking%20about%20Lisp.)


### Garbage Collection

In general, Racket re-uses the storage for a value when the garbage collector can prove that the object is unreachable from any other (reachable) value. Reachability is a low-level, abstraction-breaking concept but generally speaking, one value is reachable from a second one when there is some operation to recover the original value from the second one. We can determine if an object is reachable by using this syntax: ```make-weak-box``` and ```weak-box-value```.

Here is an example of these keywords being used to determine reachability:

```

#lang racket
(struct fish (weight color) #:transparent)
(define f (fish 7 'blue))
(define b (make-weak-box f))
(printf "b has ~s\n" (weak-box-value b))
(set! f #f)
(collect-garbage)
(printf "b has ~s\n" (weak-box-value b))

```

This will print: "b has #f" because no reference to the fish exists (other than the one in the box). 

reference: [Garbage Collection](http://web.mit.edu/racket_v612/amd64_ubuntu1404/racket/doc/guide/performance.html#%28part._.Reachability._and._.Garbage._.Collection%29)

