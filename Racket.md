# Racket Journal


## **Syntax & Semantics**
### Operators

Basic operations can be broken down into a few sub-components: Arithmetic, Comparative, Bitwise, and Assignment.

**Here are some examples of assignment operators:**

Assign: ```(define x 5)```

Once a variable is defined, we can set it to something else: ```(set! x 7)``` 

We can also assign variables using let: ```(let x [5 7])```

**Here are some examples of arithmetic operators:**

addition: ```(define x 2) (define y 5) (define z (+ x y))```

multiplication: ```(define x 2) (define y 5) (define z (* x y))``` 

division: ```(define x 2) (define y 5) (define z (/ x y))```

subtraction: ```(define x 2) (define y 5) (define z (- x y))```
 
and modulus: ```(define x 2) (define y 5) (define z (modulo x y))```

**Here are some examples of comparative operators:**

compare: ```(define x 5) (define y 5) (cond (equal? x y) (displayln #t))```

greater/less than: ```(define x 5) (define y 2) (cond (> x y) (displayln #t))``` 

greater/less than or equal to: ```(define x 0) (define y 0) (cond (=> x y) (displayln #t))```

**Here are some examples of bitwise operators:**

AND: ```(define x 5) (define y 5) (bitwise-and x y)```

OR: ```(define x 5) (define y 0) (bitwise-ior x y)``` 

Shift: ```(define x 0) (define y 1) (arithmetic-shift x y)```

XOR: ```(define x 5) (define y 5) (bitwise-ior x y)```

reference: 
<br>
[Bitwise-Operators](https://docs.racket-lang.org/reference/generic-numbers.html#%28part._.Bitwise_.Operations%29)

[Arithmetic-Operators](https://docs.racket-lang.org/reference/generic-numbers.html#%28part._.Arithmetic%29)

[Assignment-Operators](https://docs.racket-lang.org/guide/set_.html)

[Conditionals](https://docs.racket-lang.org/guide/conditionals.html)


### Code Execution

Programs should always be named as a .rkt file so that they can be compiled and run via the Dr Racket command line. Racket files are compiled and run via the Dr Racket GUI by pressing the Run button at the top right of the GUI.

[Dr Racket GUI](https://docs.racket-lang.org/drracket/example.png)

### Variable Declaration

In Racket, there are only two ways to declare a variable. The first can be done by using the ```(define)``` syntax and the other can be done by using the ```(let)``` syntax. In Racket, variables are mutable and can be re-declared after initialisation. Re-declaring a variable can be done with the ```(set!)``` syntax. It is important to note however that variables from imported modules cannot be redefined using ```(set!)```.

Here is a practical example of using a variable type:

```jsx

> (def fn foo args* args*)
> (foo)
'()
> (foo 3 4 5)
'(3 4 5)
> (def fn bar (x y . rest) (join (+ x y) rest))
> (bar 3 4)
'(7)
> (bar 3 4 5 6 7 8)
'(7 5 6 7 8)
```

reference: [Declarations](https://docs.racket-lang.org/heresy/declarations.html)
### Miscellaneous

Single lines of code can be commented on using ";":
```; Hello I am Tash```

Multi-line comments can be done like this:
```jsx
#| My name is Tash
This is my Racket journal |#
```

Racket does not require semi-colons to function. During compilation, only the inner and outer brackets ```()``` will be taken into consideration. 

Unlike the Python programming language, Racket does not require indentation. All whitespace will be ignored during compilation but proper indentation does make the code more legible.

references: 
<br>
[Comments](https://cs.uwaterloo.ca/~plragde/flaneries/TYR/Basics.html)

## Data Structures and Libraries

There are many data structures available for use in Racket. I will list just a couple of important ones.

### Arrays

While Racket may explicitly not have any "arrays", vectors can be used as a substitute and they function very similarly. We can declare a vector like so: ```(make-vector 3 2))``` where 3 is the size of the array and 2 is the value being inserted. Vectors can be used to implement other data structures such as Queues, Stacks, Trees, and Graphs. Unfortunately, unlike JavaScript, Racket cannot create vectors with mixed data types which makes them more restrictive in operation. 

Here is an example of values being appended to a list like an array:

```
> (make-vector 3 2)
'#(2 2 2)

> (define v (make-vector 5 (box 3)))
> v
'#(#&3 #&3 #&3 #&3 #&3)

> (set-box! (vector-ref v 0) 7)
> v
'#(#&7 #&7 #&7 #&7 #&7)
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

### Prototype Inheritance

In JavaScript, objects are very unique because they inherit directly from other objects. This makes objects very interconnected and every object has a link to its parent. If a request is made to an object for a property it does not have, it will directly call its parent until the property is found.

Here is an example of prototype inheritance:

```jsx
const o = {
  a: 1,
  b: 2,
  // __proto__ sets the [[Prototype]]. It's specified here
  // as another object literal.
  __proto__: {
    b: 3,
    c: 4,
  },
};

// o.[[Prototype]] has properties b and c.
// o.[[Prototype]].[[Prototype]] is Object.prototype (we will explain
// what that means later).
// Finally, o.[[Prototype]].[[Prototype]].[[Prototype]] is null.
// This is the end of the prototype chain, as null,
// by definition, has no [[Prototype]].
// Thus, the full prototype chain looks like:
// { a: 1, b: 2 } ---> { b: 3, c: 4 } ---> Object.prototype ---> null

console.log(o.a); // 1
// Is there an 'a' own property on o? Yes, and its value is 1.

console.log(o.b); // 2
// Is there a 'b' own property on o? Yes, and its value is 2.
// The prototype also has a 'b' property, but it's not visited.
// This is called Property Shadowing

console.log(o.c); // 4
// Is there a 'c' own property on o? No, check its prototype.
// Is there a 'c' own property on o.[[Prototype]]? Yes, its value is 4.

console.log(o.d); // undefined
// Is there a 'd' own property on o? No, check its prototype.
// Is there a 'd' own property on o.[[Prototype]]? No, check its prototype.
// o.[[Prototype]].[[Prototype]] is Object.prototype and
// there is no 'd' property by default, check its prototype.
// o.[[Prototype]].[[Prototype]].[[Prototype]] is null, stop searching,
// no property found, return undefined.
```

### Execution

Javascript is single-threaded so it executes calls one at a time via a stack. All calls are placed into the stack in sequential order; this makes JavaScript synchronous by nature and usually avoids the complicacies of encountering deadlocks.

We can observe the synchronous nature of JavaScript through this simple code snippet:

```jsx
  console.log('A');
      
  setTimeout(() => {
      console.log('B');
  }, 3000);
          
  console.log('C');

//output = A B C

```

### Callback Queue

JavaScript can also operate asynchronously using promises and await statements. Whenever an asynchronous call is made, it is temporarily pushed out of the stack. When the task is completed by the asynchronous call, the call is then pushed back onto the stack. This behavior is very much like a queue.

reference: [Queue](https://developer.mozilla.org/en-US/docs/Web/JavaScript/EventLoop)



> ([append](https://docs.racket-lang.org/reference/pairs.html#%28def._%28%28quote._~23~25kernel%29._append%29%29) ([list](https://docs.racket-lang.org/reference/pairs.html#%28def._%28%28quote._~23~25kernel%29._list%29%29) 1 2) ([list](https://docs.racket-lang.org/reference/pairs.html#%28def._%28%28quote._~23~25kernel%29._list%29%29) 3 4))
'(1 2 3 4)

> ([append](https://docs.racket-lang.org/reference/pairs.html#%28def._%28%28quote._~23~25kernel%29._append%29%29) ([list](https://docs.racket-lang.org/reference/pairs.html#%28def._%28%28quote._~23~25kernel%29._list%29%29) 1 2) ([list](https://docs.racket-lang.org/reference/pairs.html#%28def._%28%28quote._~23~25kernel%29._list%29%29) 3 4) ([list](https://docs.racket-lang.org/reference/pairs.html#%28def._%28%28quote._~23~25kernel%29._list%29%29) 5 6) ([list](https://docs.racket-lang.org/reference/pairs.html#%28def._%28%28quote._~23~25kernel%29._list%29%29) 7 8))
'(1 2 3 4 5 6 7 8)










































> ([procedure-result-arity](https://docs.racket-lang.org/reference/procedures.html#%28def._%28%28quote._~23~25kernel%29._procedure-result-arity%29%29) [car](https://docs.racket-lang.org/reference/pairs.html#%28def._%28%28quote._~23~25kernel%29._car%29%29))
1

> ([procedure-result-arity](https://docs.racket-lang.org/reference/procedures.html#%28def._%28%28quote._~23~25kernel%29._procedure-result-arity%29%29) [values](https://docs.racket-lang.org/reference/values.html#%28def._%28%28quote._~23~25kernel%29._values%29%29))
#f

> ([procedure-result-arity](https://docs.racket-lang.org/reference/procedures.html#%28def._%28%28quote._~23~25kernel%29._procedure-result-arity%29%29)
   ([λ](https://docs.racket-lang.org/reference/lambda.html#%28form._%28%28lib._racket%2Fprivate%2Fbase..rkt%29._~ce~bb%29%29) (x)
     ([apply](https://docs.racket-lang.org/reference/procedures.html#%28def._%28%28lib._racket%2Fprivate%2Fbase..rkt%29._apply%29%29)
      [values](https://docs.racket-lang.org/reference/values.html#%28def._%28%28quote._~23~25kernel%29._values%29%29)
      ([let](https://docs.racket-lang.org/reference/let.html#%28form._%28%28lib._racket%2Fprivate%2Fletstx-scheme..rkt%29._let%29%29) loop ()
        ([cond](https://docs.racket-lang.org/reference/if.html#%28form._%28%28lib._racket%2Fprivate%2Fletstx-scheme..rkt%29._cond%29%29)
          [([zero?](https://docs.racket-lang.org/reference/number-types.html#%28def._%28%28quote._~23~25kernel%29._zero~3f%29%29) ([random](https://docs.racket-lang.org/reference/generic-numbers.html#%28def._%28%28lib._racket%2Fprivate%2Fbase..rkt%29._random%29%29) 10)) '()]
          [[else](https://docs.racket-lang.org/reference/if.html#%28form._%28%28lib._racket%2Fprivate%2Fletstx-scheme..rkt%29._else%29%29) ([cons](https://docs.racket-lang.org/reference/pairs.html#%28def._%28%28quote._~23~25kernel%29._cons%29%29) 1 (loop))])))))
#f