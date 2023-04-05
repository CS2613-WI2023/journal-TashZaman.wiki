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

Programs should always be named as a .m file so that they can be compiled and run via the MATLAB Command Window. MATLAB files are compiled and run via the MATLAB GUI by pressing the Run button at the top of the GUI.

![MATLAB GUI](https://lh6.googleusercontent.com/-sF4xG3kN_y8/UiRpLZ9gLYI/AAAAAAAAA8Y/gun-0mzcFac/s400/runMATLAB2.png)

### Variable Declaration

In MATLAB, variables do not have to be defined with a specific type. The MATLAB compiler will interpret the variable based on what it is being set to. Semi-colons are not required for compilation in MATLAB; in fact, not including a semi-colon will output the result of a statement to the Command Window. To avoid accidentally outputting to the Command Window, it is best practice in MATLAB to put a semi-colon at the end of a statement. Other than that, variables can be easily declared by using the '=' operation.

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
[Vectors](https://docs.racket-lang.org/reference/vectors.html)

### Objects

Surprisingly enough, Racket is actually capable of implementing objects. While we may not have done this in the assignment as most of that code was all functional, it does not omit the fact that objects can be created albeit inefficiently. Typed Racket does not use the "is-a?" predicate to refine object types because the target object may have been created in untyped code and "is-a?" does not check the types of fields and methods. This can lead to many issues when it comes to polymorphism and inheritance.


Here is an example of an object:

```
(define (describe obj)
  (printf "Hello ~a\n" obj))
(define table%
  (class object%
    (define/public (describe-self)
      (describe this))
    (super-new)))
 

> (send (new table%) describe-self)
Hello #(struct:object:table% ...)

```

### Stencil Vectors

One of the more unique data structures in Racket is the stencil vector. These are vectors that have an associated 2's compliment bit mask applied. This is very helpful when working with bitwise operations and it's the first time that I have come across such a data structure so I wanted to make a note of it. 

Here is a table illustrating the Stencil Vector in action:

```jsx
> (define st-vec (stencil-vector #b101 'a 'b))
> (stencil-vector-update st-vec #b0 #b10 'c)
#<stencil 7: a c b>

> (stencil-vector-update st-vec #b0 #b1000 'c)
#<stencil 13: a b c>

> st-vec ; unchanged by updates
#<stencil 5: a b>

> (stencil-vector-update st-vec #b1 #b1 'c)
#<stencil 5: c b>

> (stencil-vector-update st-vec #b100 #b100 'c)
#<stencil 5: a c>

> (stencil-vector-update st-vec #b100 #b0)
#<stencil 1: a>
```

reference: 
<br>
[Stencil Vectors](https://docs.racket-lang.org/reference/stencil_vectors.html)

## Supported Paradigms 

### Object-Oriented



As discussed previously, Python has the ability to create objects. As with all object-oriented languages, it is capable of inheritance and polymorphism. Object-oriented programming allows for less redundancy and more reusability. It is also easier to understand object-oriented code. However, Racket has many fringe cases where object-oriented programming cannot be used so it is more often used as a functional language.

Here is a quick example of object-oriented programming:

```jsx
(class object%
  (init size)                ; initialization argument
 
  (define current-size size) ; field
 
  (super-new)                ; superclass initialization
 
  (define/public (get-size)
    current-size)
 
  (define/public (grow amt)
    (set! current-size (+ amt current-size)))
 
  (define/public (eat other-fish)
    (grow (send other-fish get-size))))
```

reference: [Object-oriented](https://docs.racket-lang.org/guide/classes.html)

### Functional

Racket is mostly used for pure/impure functional programming. In this paradigm, functions are considered 'pure' and are used for a desired outcome. Data should also not be changeable in this paradigm. Implementing straightforward functions allows for bugs to occur less frequently. This style also allows for more efficient refactoring since all of the functionality is broken up. Racket often treats its functions and variables as mathematical equations which make this paradigm feasible. As Racket is mostly known as a functional language, there is not much difficulty in reading and interpreting. 

Here is an example of functional programming:

```jsx
> (define (translate s)
    (cond
      [(equal? s 'plus) +]
      [(equal? s 'minus) -]))
> ((translate 'plus) 3 4)
7
```

We can also look at some more advanced examples of functional programming:

```
> (struct point (x y))
(define (test2 v)
  (match v
    [(list a b) (point a b)]
    [(cons f r) (list r f)]
    [(point p q) (sqrt (+ (* p p) (* q q)))]))
 

> (test2 '(4 5))
(point  4 5)

> (test2 '(1 2 3))
'((2 3) 1)

> (test2 (point 3 4))
5
```

### Procedural

Racket can also handle the procedural paradigm well. The utility of any program in this paradigm is broken into multiple subroutines that operate in a sequential manner to complete a task. All of the data and functions are treated as two separate entities instead of being encapsulated in a class. The great thing about procedural programming is that it is easier to understand. It can also be easier to code in the procedural paradigm as many of the functions are designed in a methodical way. Unfortunately, procedural programming suffers the same security issues as the object-oriented paradigm and because each function is given a unique task, it can be difficult to make the code reusable.

Here is an example of the procedural approach:

```jsx
> (procedure-result-arity car)
1

> (procedure-result-arity values)
#f

> (procedure-result-arity
   (λ (x)
     (apply
      values
      (let loop ()
        (cond
          [(zero? (random 10)) '()]
          [else (cons 1 (loop))])))))
#f
```

reference: [Procedural](https://docs.racket-lang.org/reference/procedures.html)

## Under-the-Hood

### Call Optimization

When the compiler detects a function call to an immediately visible function, it generates more efficient code than for a generic call. Within a module form, defined variables are lexically scoped like left-to-right bindings, and definitions within a module, therefore, permit call optimizations.

Here is an example of Call Optimization from:

```jsx
(letrec ([odd (lambda (x)
                (if (zero? x)
                    #f
                    (even (sub1 x))))]
         [even (lambda (x)
                 (if (zero? x)
                     #t
                     (odd (sub1 x))))])
  (odd 40000000))
```

To this:

```
(define (odd x) ....)
(define (even x) ....)

```
reference: [Call Optimization](http://web.mit.edu/racket_v612/amd64_ubuntu1404/racket/doc/guide/performance.html#%28part._.J.I.T%29)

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

