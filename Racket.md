# JavaScript Journal


## **Syntax & Semantics**
### Operators

Basic operations can be broken down into a few sub-components: Arithmetic, Comparative, Bitwise, and Assignment.

**Here are some examples of assignment operators:**

assign: ```(define x 5)```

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

In JavaScript, variables can be declared in 4 different ways. The first way would be to use var: ```var x = 5```. Once a variable has been declared as type var, it can also be re-declared later. The second way would be to use let: ```let x = 5```. Once a variable has been declared as type let, it cannot be re-declared later. The third way would be to use const: ```const x = 5```. Once a variable has been declared as type const, similar to 'let', it cannot be re-declared later. The final way would be to not have a variable type when declaring it. Similar to 'var', it can be re-declared later. Omitting a variable type is not good programming practice in JavaScript.

Here is a practical example of using a variable type:

```jsx
<html>
<body>

<h1>JavaScript Variables</h1>

<p>Create a variable, assign a value to it, and display it:</p>

<p id="demo"></p>

<script>
let carName = "Volvo"; //declare carName to type let

document.getElementById("demo").innerHTML = carName;
</script>

</body>
</html>
```

reference: [Variable Types](https://www.w3schools.com/js/js_variables.asp)
### Miscellaneous

Single lines of code can be commented on using "//":
```// Hello I am Tash```

Multi-line comments can be done like this:
```jsx
/* My name is Tash
This is my JavaScript journal *\
```

JavaScript does not require semi-colons to function. Whenever a semi-colon is needed, it will be automatically added during compilation. However, it is still a good programming practice to include semi-colons. 

Unlike Python, JavaScript also does not require indentation. All whitespace will be ignored during compilation but proper indentation does make the code more legible.

references: 
[Comments](https://www.w3schools.com/js/js_comments.asp)

[Semicolon](https://www.geeksforgeeks.org/semicolon-in-javascript/)

[Indentation](https://codehs.com/glossary/term/15)
## Data Structures and Libraries

There are many data structures available for use in javascript. I will list just a couple of important ones.

### Arrays

As with most programming languages, JavaScript is capable of defining arrays. Arrays can be used to create many different data structures such as Queues, Stacks, Trees, and Graphs. JavaScript arrays have the unique of being indexed in sequence which can make sorting more efficient. Arrays can also be implemented with mixed data types which may be helpful in some niche scenarios.

Here is an example of an array:

```
const fruits = ["Banana", "Orange", "Apple", "Mango"];
let fruit = fruits[0];
```

reference: [Arrays](https://www.w3schools.com/js/js_arrays.asp)

### Objects

Something that surprised me was that JavaScript is capable of implementing objects. My initial thoughts were that JavaScript was mainly used for functional purposes but working on the assignment changed this notion. In JavaScript, objects are mutable which allows them to be very flexible. Unfortunately, JavaScript objects may not be the most secure due to the non-existance of the 'private' declaration.

Here is an example of an object:

```
const person = {
  firstName: "John",
  lastName: "Doe",
  age: 50,
  eyeColor: "blue"
};
```

### HashTables

HashTables are an interesting data structure in JavaScript. Like arrays, HashTables are able to store information in a list yet they also come with the benefit of introducing a key system. Keys allow for quicker searching and more security when handling information. Unfortunately due to the nature of JavaScript, HashTables are mutable so they can be easily compromised due to a lack of integrity.

Here is a table illustrating the efficiency of HashTables:

| Algorithm      | Average | Worst Case      |
| -------------- | ------- | --------------- |
| Space          | O(n)    | O(n)            |
| Search         | O(1)    | O(n)            |
| insert         | O(1)    | O(n)            |
| delete         | O(1)    | O(n)            |

Here is an example of a HashTable:

```jsx
const collection = new Map();

collection.set("Nathan", "555-0182");
collection.set("Jane", "555-0182");

console.log(collection.get("Nathan")); // 555-0182
console.log(collection.size); // 2
```

reference: [HashTable](https://www.freecodecamp.org/news/javascript-hash-table-associative-array-hashing-in-js/)

## Supported Paradigms 

### Object-Oriented

As discussed previously, JavaScript has the ability to create objects. As with all object-oriented languages, it is capable of inheritance and polymorphism. Object-oriented programming allows for less redundancy and more reusability. It is also easier to understand object-oriented code. However, object-oriented code is not the most secure due to its lack of privacy. 

Here is a quick example of object-oriented programming:

```jsx
// Object.create() example a
    // simple object with some properties
    const coder = {
        isStudying : false,
        printIntroduction : function(){
            console.log(`My name is ${this.name}. Am I 
              studying?: ${this.isStudying}.`)
        }
    }
    // Object.create() method
    const me = Object.create(coder);
      
    // "name" is a property set on "me", but not on "coder"
    me.name = 'Mukul'; 
      
    // Inherited properties can be overwritten
    me.isStudying = true; 
      
    me.printIntroduction(); 

```

reference: [Object-oriented](https://www.geeksforgeeks.org/introduction-object-oriented-programming-javascript/)

### Functional

JavaScript can also work as a functional language. In this paradigm, functions are considered 'pure' and are used for a desired outcome. Data should also not be changeable in this paradigm. Implementing straightforward functions allows for bugs to occur less frequently. This style also allows for more efficient refactoring since all of the functionality is broken up. JavaScript has the unique property to allow functions to behave similarly to objects which makes this paradigm feasible. Unfortunately, functional code is also much harder to read than other paradigms.

Here is an example of functional programming:

```jsx
const duplicate = (str, n) =>  n < 1 ? '' : str + duplicate(str, n-1);
duplicate('hooray!', 3)  
// hooray!hooray!hooray!
```

### Procedural

JavaScript is most well-known for its procedural paradigm. The utility of any program in this paradigm is broken into multiple subroutines that operate in a sequential manner to complete a task. All of the data and functions are treated as two separate entities instead of being encapsulated in a class. The great thing about procedural programming is that it is easier to understand. It can also be easier to code in the procedural paradigm as many of the functions are designed in a methodical way. Unfortunately, procedural programming suffers the same security issues as the object-oriented paradigm and because each function is given a unique task, it can be difficult to make the code reusable.

Here is an example of the procedural approach:

```jsx
const h1 = document.getElementById("h1");
const btn = document.getElementById("btn");
const displayCount = document.getElementById("count");
let counter = 0;

const colorArray = [
  "#FF6633",
  "#FFB399",
  "#FF33FF",
  "#FFFF99",
  "#00B3E6",
  "#E6B333",
  "#3366E6",
  "#999966",
  "#99FF99",
  "#B34D4D",
  "#80B300",
  "#809900",
  "#E6B3B3",
  "#6680B3",
  "#66991A",
];

btn.onclick = function () {
  const randomNumber = Math.ceil(Math.random() * colorArray.length);
  h1.style.color = colorArray[randomNumber];
  displayCount.innerHTML = `clicked ${counter} times`;
  counter++;
};
```

reference: [Procedural](https://hashnode.com/post/procedural-oop-and-functional-programming-ckzzxcttl05ixl0nvac9i4tyu)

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



