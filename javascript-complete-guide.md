# JavaScript Complete Guide: Beginner to Advanced

Detailed notes with explanations and example code.

## Contents

1. Introduction and Setup
2. Variables
3. Data Types
4. Type Conversion
5. Operators
6. Conditions
7. Loops
8. Functions
9. Scope, Hoisting and Closures
10. Strings
11. Numbers, Math and Dates
12. Arrays
13. Objects
14. Destructuring, Spread and Rest
15. Map and Set
16. The `this` Keyword
17. Prototypes and Classes
18. Error Handling
19. Asynchronous JavaScript
20. Event Loop
21. Modules
22. DOM Manipulation
23. Events
24. Forms and Validation
25. Browser Storage
26. Fetch API
27. Iterators and Generators
28. Regular Expressions
29. Useful Patterns
30. Best Practices and Common Mistakes
31. Mini Project: To-Do App
32. Interview Questions
33. Practice Exercises

---

## 1. Introduction and Setup

**JavaScript (JS)** is a programming language that makes web pages interactive. It also runs on servers (Node.js, Deno, Bun), mobile apps and desktop apps.

- **HTML** gives the structure of a page.
- **CSS** gives the style.
- **JavaScript** gives the behaviour.

**ECMAScript (ES)** is the official standard of the language. ES2015 (also called ES6) added many modern features, and a new edition is released every year.

JavaScript is *dynamically typed* (a variable can hold any type) and *single-threaded* (it runs one piece of your code at a time on the main thread).

### How to run JavaScript

**1. Browser console:** press `F12` and open the **Console** tab.

**2. Inside an HTML file:**

```html
<!DOCTYPE html>
<html>
<body>
  <h1>Hello</h1>
  <!-- defer: run after the HTML is parsed -->
  <script src="app.js" defer></script>
</body>
</html>
```

**3. Node.js:** install it, then run `node app.js` in a terminal.

### Output and comments

```js
console.log("Hello, World!");   // normal message
console.warn("Be careful");     // warning
console.error("Something broke"); // error
console.table([{ name: "Asha", age: 25 }]); // table view

// Single-line comment
/* Multi-line
   comment */
```

---

## 2. Variables

A variable is a named place to keep a value.

| Keyword | Scope | Reassign | Redeclare | Use it when |
|---|---|---|---|---|
| `const` | block | No | No | Default choice |
| `let` | block | Yes | No | The value will change |
| `var` | function | Yes | Yes | Old code only |

```js
const country = "India";
let score = 10;
score = 20; // allowed

// country = "Nepal"; // TypeError: Assignment to constant variable

// const protects the binding, not the contents
const user = { name: "Ravi" };
user.name = "Kiran";  // allowed
// user = {};         // not allowed
```

### Naming rules

- Names can use letters, digits, `_` and `$`, but cannot start with a digit.
- Names are case sensitive: `age` and `Age` are different.
- Reserved words such as `class` or `return` cannot be used.
- Use `camelCase` for variables, `PascalCase` for classes and `UPPER_CASE` for fixed constants.

---

## 3. Data Types

### Primitive types (copied by value)

| Type | Example | Meaning |
|---|---|---|
| `string` | `"hello"` | Text |
| `number` | `42`, `3.14` | Integers and decimals |
| `bigint` | `9007199254740993n` | Very large integers |
| `boolean` | `true`, `false` | Yes or no |
| `undefined` | `undefined` | No value assigned yet |
| `null` | `null` | Empty on purpose |
| `symbol` | `Symbol("id")` | Unique identifier |

### Reference type (copied by reference)

Objects, including arrays and functions.

```js
console.log(typeof "hi");      // "string"
console.log(typeof 5);         // "number"
console.log(typeof undefined); // "undefined"
console.log(typeof null);      // "object" (a famous old bug)
console.log(typeof []);        // "object"
console.log(Array.isArray([])); // true
console.log(typeof function () {}); // "function"
```

### Value vs reference

```js
let a = 10;
let b = a;
b = 99;
console.log(a); // 10, because the value was copied

const x = { n: 10 };
const y = x;
y.n = 99;
console.log(x.n); // 99, because both point to one object
```

---

## 4. Type Conversion

```js
// Explicit conversion (recommended)
console.log(Number("42"));      // 42
console.log(Number("42px"));    // NaN (Not a Number)
console.log(parseInt("42px", 10)); // 42
console.log(parseFloat("3.5kg"));  // 3.5
console.log(String(100));       // "100"
console.log(Boolean(""));       // false

// Implicit conversion (coercion)
console.log("5" + 2);  // "52"  (+ joins strings)
console.log("5" - 2);  // 3     (- converts to number)
console.log("5" * "2"); // 10
console.log(true + 1); // 2
```

### Falsy values

These become `false` in a condition: `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN`.

Other values are truthy, including `"0"`, `"false"`, `[]` and `{}`.

---

## 5. Operators

```js
// Arithmetic
console.log(7 + 3, 7 - 3, 7 * 3, 7 / 2); // 10 4 21 3.5
console.log(7 % 3);  // 1 (remainder)
console.log(2 ** 3); // 8 (power)

// Assignment
let n = 5;
n += 2; // 7
n *= 3; // 21
n++;    // 22

// Comparison
console.log(5 == "5");  // true  (converts types)
console.log(5 === "5"); // false (checks type and value)
console.log(5 !== "5"); // true

// Logical
console.log(true && false); // false (AND)
console.log(true || false); // true  (OR)
console.log(!true);         // false (NOT)

// Ternary
const age = 20;
const type = age >= 18 ? "Adult" : "Minor";

// Nullish coalescing: fallback only for null or undefined
console.log(0 || 100); // 100
console.log(0 ?? 100); // 0

// Optional chaining: no error if a part is missing
const user = {};
console.log(user.address?.city); // undefined

// Logical assignment
let title = null;
title ??= "Untitled"; // "Untitled"
```

**Rule:** use `===` and `!==` in almost all cases.

---

## 6. Conditions

```js
const marks = 72;

if (marks >= 90) {
  console.log("A");
} else if (marks >= 70) {
  console.log("B"); // this runs
} else {
  console.log("C");
}
```

### switch

Use it to compare one value with many fixed values. Without `break`, execution continues into the next case.

```js
const day = "sat";

switch (day) {
  case "sat":
  case "sun":
    console.log("Weekend");
    break;
  case "mon":
    console.log("Start of week");
    break;
  default:
    console.log("Weekday");
}
```

---

## 7. Loops

```js
// for: when you know the count
for (let i = 1; i <= 3; i++) console.log(i);

// while: checks the condition first
let k = 0;
while (k < 3) k++;

// do...while: runs at least once
let m = 0;
do { m++; } while (m < 3);

// for...of: values of arrays, strings, Maps, Sets
for (const fruit of ["apple", "mango"]) console.log(fruit);

// for...in: keys of an object
const car = { brand: "Tata", year: 2024 };
for (const key in car) console.log(key, car[key]);

// break stops the loop, continue skips one round
for (let i = 0; i < 10; i++) {
  if (i === 2) continue;
  if (i === 5) break;
  console.log(i); // 0 1 3 4
}
```

---

## 8. Functions

A function is a reusable block of code.

```js
// Declaration (can be called before this line)
function add(a, b) {
  return a + b;
}

// Expression
const subtract = function (a, b) {
  return a - b;
};

// Arrow function
const multiply = (a, b) => a * b;
const square = x => x * x;
const makeUser = name => ({ name }); // wrap objects in ()

// Default parameter
function greet(name = "Guest") {
  return `Hello, ${name}`;
}

// Rest parameter: collects arguments into an array
function sum(...nums) {
  return nums.reduce((total, n) => total + n, 0);
}
console.log(sum(1, 2, 3, 4)); // 10
```

### Callbacks and higher-order functions

A **callback** is a function passed to another function. A **higher-order function** accepts or returns a function.

```js
function calculate(a, b, operation) {
  return operation(a, b);
}
console.log(calculate(4, 5, (x, y) => x + y)); // 9

function multiplier(factor) {
  return n => n * factor;
}
const double = multiplier(2);
console.log(double(8)); // 16
```

### IIFE and recursion

```js
// IIFE: runs immediately
(function () {
  console.log("Run once");
})();

// Recursion: a function calls itself. It needs a stop condition.
function factorial(n) {
  if (n <= 1) return 1;
  return n * factorial(n - 1);
}
console.log(factorial(5)); // 120
```

---

## 9. Scope, Hoisting and Closures

### Scope

Scope decides where a variable can be used: **global**, **function**, **block** `{}` or **module**.

```js
const globalValue = "everywhere";

function demo() {
  const inside = "only in demo";
  if (true) {
    let block = "only in this block";
    console.log(globalValue, inside, block);
  }
  // console.log(block); // ReferenceError
}
demo();
```

### Hoisting

Declarations are registered before the code runs.

```js
console.log(a); // undefined (var is hoisted with undefined)
var a = 5;

// console.log(b); // ReferenceError: temporal dead zone
let b = 5;

sayHi(); // works: function declarations are fully hoisted
function sayHi() { console.log("Hi"); }
```

### Closures

A closure is a function that remembers variables from the place where it was created, even after the outer function has finished.

```js
function createCounter() {
  let count = 0; // private
  return {
    increment: () => ++count,
    value: () => count,
  };
}

const counter = createCounter();
counter.increment();
counter.increment();
console.log(counter.value()); // 2
```

Closures are used for private data, event handlers and function factories.

---

## 10. Strings

Strings are **immutable**: methods return a new string.

```js
const text = "  JavaScript is fun  ";
const clean = text.trim();

console.log(clean.length);            // 17
console.log(clean[0]);                // "J"
console.log(clean.at(-1));            // "n"
console.log(clean.toUpperCase());
console.log(clean.includes("fun"));   // true
console.log(clean.startsWith("Java")); // true
console.log(clean.indexOf("Script")); // 4
console.log(clean.slice(0, 4));       // "Java"
console.log(clean.replace("fun", "powerful"));
console.log(clean.replaceAll("a", "@"));
console.log(clean.split(" "));        // ["JavaScript", "is", "fun"]
console.log("7".padStart(3, "0"));    // "007"
console.log("ab".repeat(3));          // "ababab"

// Template literal
const name = "Meena";
console.log(`Hi ${name},
2 + 3 = ${2 + 3}`);
```

---

## 11. Numbers, Math and Dates

```js
console.log(0.1 + 0.2);                  // 0.30000000000000004
console.log(Math.abs(0.1 + 0.2 - 0.3) < Number.EPSILON); // true
console.log((3.14159).toFixed(2));       // "3.14" (a string)
console.log(Number.isInteger(5));        // true
console.log(Number.isNaN(NaN));          // true
console.log((1234567).toLocaleString("en-IN")); // "12,34,567"

console.log(Math.round(4.5)); // 5
console.log(Math.floor(4.9)); // 4
console.log(Math.ceil(4.1));  // 5
console.log(Math.max(1, 9, 3), Math.min(1, 9, 3)); // 9 1

// Random integer from min to max (both included)
const randomInt = (min, max) =>
  Math.floor(Math.random() * (max - min + 1)) + min;

// Dates: months start from 0
const now = new Date();
const d = new Date(2026, 0, 26); // 26 January 2026
console.log(d.getFullYear(), d.getMonth(), d.getDate()); // 2026 0 26
console.log(d.toLocaleDateString("en-IN", { dateStyle: "long" }));
console.log(now.toISOString());
```

> The newer `Temporal` API is a better way to handle dates. Check that your browser or Node.js version supports it before using it.

---

## 12. Arrays

An array is an ordered list. Index starts at 0.

### Adding and removing (changes the original)

```js
const arr = [1, 2, 3];
arr.push(4);      // add at end      [1,2,3,4]
arr.pop();        // remove from end [1,2,3]
arr.unshift(0);   // add at start    [0,1,2,3]
arr.shift();      // remove at start [1,2,3]
arr.splice(1, 1, "a", "b"); // at index 1 remove 1, insert 2
console.log(arr); // [1, "a", "b", 3]
```

### Searching

```js
const nums = [5, 12, 8, 130, 44];
console.log(nums.includes(8));            // true
console.log(nums.indexOf(12));            // 1
console.log(nums.find(n => n > 10));      // 12
console.log(nums.findIndex(n => n > 10)); // 1
console.log(nums.findLast(n => n > 10));  // 44
console.log(nums.some(n => n > 100));     // true
console.log(nums.every(n => n > 0));      // true
```

### Transforming

```js
const prices = [100, 200, 300];

const withTax = prices.map(p => p * 1.18);      // new array, same length
const costly = prices.filter(p => p > 150);     // [200, 300]
const total = prices.reduce((sum, p) => sum + p, 0); // 600
prices.forEach((p, i) => console.log(i, p));    // returns nothing

console.log(prices.slice(0, 2));        // [100, 200] (copy of part)
console.log(prices.concat([400]));      // joins arrays
console.log(prices.join(" - "));        // "100 - 200 - 300"
console.log([1, [2, [3]]].flat(2));     // [1, 2, 3]
console.log(["a b", "c"].flatMap(s => s.split(" "))); // ["a","b","c"]
console.log(Array.from({ length: 3 }, (_, i) => i + 1)); // [1,2,3]
```

### Sorting

`sort()` and `reverse()` change the original. `toSorted()` and `toReversed()` return a copy.

```js
const list = [10, 1, 5];
console.log(list.toSorted());                // [1, 10, 5] (compares as text!)
console.log(list.toSorted((a, b) => a - b)); // [1, 5, 10]
console.log(list.toSorted((a, b) => b - a)); // [10, 5, 1]
console.log(list);                           // [10, 1, 5] unchanged
```

---

## 13. Objects

An object stores data as `key: value` pairs.

```js
const student = {
  name: "Arjun",
  marks: 85,
  "home city": "Mysuru",
  report() {
    return `${this.name}: ${this.marks}`;
  },
};

console.log(student.name);         // dot notation
console.log(student["home city"]); // bracket notation
const key = "marks";
console.log(student[key]);         // dynamic key

student.grade = "A";      // add
delete student.grade;     // delete
console.log("name" in student);            // true
console.log(Object.hasOwn(student, "age")); // false
```

### Useful methods

```js
const scores = { math: 90, science: 80 };

console.log(Object.keys(scores));    // ["math", "science"]
console.log(Object.values(scores));  // [90, 80]
console.log(Object.entries(scores)); // [["math",90],["science",80]]

for (const [subject, mark] of Object.entries(scores)) {
  console.log(subject, mark);
}

const frozen = Object.freeze({ a: 1 }); // cannot be changed (shallow)
const people = [
  { name: "A", city: "Pune" },
  { name: "B", city: "Delhi" },
  { name: "C", city: "Pune" },
];
console.log(Object.groupBy(people, p => p.city));
```

### Copying and JSON

```js
const original = { a: 1, nested: { b: 2 } };
const shallow = { ...original };          // nested object is shared
const deep = structuredClone(original);   // fully independent

const json = JSON.stringify(original);    // object -> text
const back = JSON.parse(json);            // text -> object
console.log(JSON.stringify(original, null, 2)); // pretty print
```

---

## 14. Destructuring, Spread and Rest

```js
// Array destructuring
const [first, , third = 0] = [1, 2, 3];

// Swap values
let p = 1, q = 2;
[p, q] = [q, p];

// Object destructuring with rename and default
const config = { host: "localhost", db: { name: "shop" } };
const { host: server, port = 3000, db: { name } } = config;
console.log(server, port, name); // localhost 3000 shop

// In parameters
function show({ title, pages = 0 }) {
  console.log(title, pages);
}
show({ title: "JS Notes" });

// Spread: expands
const merged = [...[1, 2], ...[3]];
const settings = { ...{ theme: "light", size: 12 }, theme: "dark" };

// Rest: collects
const [head, ...tail] = [1, 2, 3];          // tail = [2, 3]
const { size, ...others } = settings;       // others = { theme: "dark" }
```

---

## 15. Map and Set

**Map** is a key-value collection where a key can be any type. **Set** is a collection of unique values.

```js
const map = new Map();
map.set("name", "Sara");
map.set(1, "one");
console.log(map.get("name"), map.has(1), map.size); // Sara true 2
for (const [k, v] of map) console.log(k, v);

const set = new Set([1, 2, 2, 3]);
set.add(4);
set.delete(1);
console.log([...set]); // [2, 3, 4]

const unique = [...new Set(["a", "b", "a"])]; // remove duplicates

// Set operations (ES2025: needs a recent browser or Node 22+)
const a = new Set([1, 2, 3]);
const b = new Set([3, 4]);
console.log(a.union(b));        // {1,2,3,4}
console.log(a.intersection(b)); // {3}
console.log(a.difference(b));   // {1,2}
```

`WeakMap` and `WeakSet` hold objects weakly, so unused objects can be garbage collected.

---

## 16. The `this` Keyword

The value of `this` depends on **how a function is called**.

| Call style | `this` is |
|---|---|
| `obj.method()` | `obj` |
| `new Fn()` | the new object |
| `fn.call(x)`, `fn.apply(x)`, `fn.bind(x)` | `x` |
| plain `fn()` | `undefined` in strict mode, else the global object |
| arrow function | taken from the surrounding code |

```js
const person = {
  name: "Lata",
  hello() { return this?.name; },
  later() {
    setTimeout(() => console.log(this.name), 100); // arrow keeps this
  },
};

console.log(person.hello()); // "Lata"
const loose = person.hello;
console.log(loose());        // undefined: the object is lost
const bound = person.hello.bind(person);
console.log(bound());        // "Lata"

function intro(greeting, mark) {
  return `${greeting}, ${this.name}${mark}`;
}
console.log(intro.call(person, "Hi", "!"));    // arguments one by one
console.log(intro.apply(person, ["Hey", "."])); // arguments as array
```

---

## 17. Prototypes and Classes

Every object has a hidden link to a **prototype** object. If a property is not found on the object, JavaScript searches the prototype chain.

```js
const animal = { eats: true };
const dog = Object.create(animal);
dog.barks = true;
console.log(dog.eats); // true (from the prototype)
console.log(Object.getPrototypeOf(dog) === animal); // true
```

### Classes

Classes are a cleaner syntax over prototypes.

```js
class Account {
  #balance = 0;              // private field
  static bankName = "Demo Bank";

  constructor(owner) {
    this.owner = owner;
  }

  deposit(amount) {
    if (amount <= 0) throw new Error("Amount must be positive");
    this.#balance += amount;
    return this;             // allows chaining
  }

  get balance() {
    return this.#balance;
  }

  describe() {
    return `${this.owner}: ${this.#balance}`;
  }
}

class SavingsAccount extends Account {
  constructor(owner, rate) {
    super(owner);            // call parent constructor first
    this.rate = rate;
  }

  describe() {               // method overriding
    return `Savings, ${super.describe()}`;
  }
}

const acc = new SavingsAccount("Nisha", 4);
acc.deposit(500).deposit(250);
console.log(acc.balance);    // 750
console.log(acc.describe()); // "Savings, Nisha: 750"
console.log(Account.bankName);
```

**Four ideas of OOP:** encapsulation (hide data), inheritance (reuse), polymorphism (same method name, different behaviour) and abstraction (show only what is needed).

---

## 18. Error Handling

```js
try {
  JSON.parse("{bad json}");
} catch (error) {
  console.log(error.name);    // SyntaxError
  console.log(error.message);
} finally {
  console.log("Always runs");
}
```

### Custom errors

```js
class ValidationError extends Error {
  constructor(message, field) {
    super(message);
    this.name = "ValidationError";
    this.field = field;
  }
}

function register(age) {
  if (age < 18) throw new ValidationError("Too young", "age");
  return "Registered";
}

try {
  register(15);
} catch (error) {
  if (error instanceof ValidationError) {
    console.log(error.field, error.message);
  } else {
    throw error; // do not hide unknown errors
  }
}
```

| Error type | Cause |
|---|---|
| `SyntaxError` | Code or JSON is written wrongly |
| `ReferenceError` | Variable does not exist |
| `TypeError` | Wrong type of value, e.g. calling a non-function |
| `RangeError` | Value is outside the allowed range |

---

## 19. Asynchronous JavaScript

Slow work (network, timers, files) should not block other code.

```js
console.log("1");
setTimeout(() => console.log("3"), 1000);
console.log("2"); // Output: 1, 2, 3

const id = setInterval(() => console.log("tick"), 500);
setTimeout(() => clearInterval(id), 2000);
```

### Callbacks

Nested callbacks become hard to read. This is called **callback hell**.

```js
setTimeout(() => {
  console.log("Step 1");
  setTimeout(() => {
    console.log("Step 2");
  }, 500);
}, 500);
```

### Promises

A Promise is a future result. It is **pending**, then **fulfilled** or **rejected**.

```js
function getUser(id) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (id > 0) resolve({ id, name: "Om" });
      else reject(new Error("Invalid id"));
    }, 500);
  });
}

getUser(1)
  .then(user => user.name)
  .then(name => console.log(name))
  .catch(error => console.error(error.message))
  .finally(() => console.log("Done"));
```

### async / await

A cleaner way to use Promises. An `async` function always returns a Promise.

```js
const wait = ms => new Promise(resolve => setTimeout(resolve, ms));

async function run() {
  try {
    await wait(500);
    console.log("After half a second");
  } catch (error) {
    console.error(error);
  }
}
run();
```

### Running tasks together

```js
const delay = (value, ms) =>
  new Promise(resolve => setTimeout(() => resolve(value), ms));

async function demo() {
  // Sequential: about 2 seconds
  const a = await delay("A", 1000);
  const b = await delay("B", 1000);

  // Parallel: about 1 second
  const [c, d] = await Promise.all([delay("C", 1000), delay("D", 1000)]);
  console.log(a, b, c, d);
}
demo();
```

| Method | Result |
|---|---|
| `Promise.all` | All succeed, or reject at the first failure |
| `Promise.allSettled` | Waits for all and reports each result |
| `Promise.race` | First one to settle |
| `Promise.any` | First one to succeed |

---

## 20. Event Loop

The **event loop** lets single-threaded JavaScript handle async work.

1. Synchronous code runs on the **call stack**.
2. Timers and network requests are handled by the browser or Node.js.
3. Finished work waits in a queue.
4. When the stack is empty, all **microtasks** (promise callbacks) run first.
5. Then one **task** (timer, event) runs, and the cycle repeats.

```js
console.log("A");
setTimeout(() => console.log("B"), 0);
Promise.resolve().then(() => console.log("C"));
console.log("D");
// Output: A D C B
```

---

## 21. Modules

Modules split code into separate files.

**math.js**

```js
export const PI = 3.14159;
export function area(r) {
  return PI * r * r;
}
export default function hello() {
  return "Math module";
}
```

**app.js**

```js
import hello, { PI, area as circleArea } from "./math.js";
console.log(hello(), PI, circleArea(2));

// Load only when needed
const module = await import("./math.js");
console.log(module.area(3));
```

In HTML use `<script type="module" src="app.js"></script>`. Modules must be served by a local server, not opened directly as a file. In Node.js, set `"type": "module"` in `package.json`.

---

## 22. DOM Manipulation

The **DOM** (Document Object Model) is the browser's tree of page elements. Sections 22 to 26 need a browser.

```html
<div id="box" class="card">
  <p class="item">One</p>
  <ul id="list"></ul>
</div>
```

```js
// Select
const box = document.getElementById("box");
const item = document.querySelector(".item");     // first match
const items = document.querySelectorAll(".item"); // all matches

// Change content and style
item.textContent = "Updated";  // safe for user text
box.style.background = "lightyellow";
box.classList.add("active");
box.classList.toggle("hidden");
box.setAttribute("data-id", "7");
console.log(box.dataset.id);   // "7"

// Create and remove
const li = document.createElement("li");
li.textContent = "New item";
document.querySelector("#list").append(li);
li.remove();
```

> **Security:** never put user input into `innerHTML`. It can run malicious code (XSS). Use `textContent`.

---

## 23. Events

```html
<button id="btn">Click me</button>
<ul id="menu"><li>Home</li><li>About</li></ul>
```

```js
const btn = document.querySelector("#btn");

function handleClick(event) {
  console.log(event.type, event.target);
}
btn.addEventListener("click", handleClick);
btn.removeEventListener("click", handleClick);

document.addEventListener("keydown", e => console.log(e.key));

// Delegation: one listener on the parent handles all children
document.querySelector("#menu").addEventListener("click", e => {
  const li = e.target.closest("li");
  if (li) console.log(li.textContent);
});
```

Common events: `click`, `input`, `change`, `submit`, `keydown`, `mouseover`, `scroll`, `load`, `DOMContentLoaded`.

**Bubbling:** an event starts at the target and moves up to the parents. `event.stopPropagation()` stops it. `event.preventDefault()` stops the browser's default action.

---

## 24. Forms and Validation

```html
<form id="signup">
  <input name="email" type="email" required>
  <input name="password" type="password" required minlength="8">
  <button>Sign up</button>
  <p id="message"></p>
</form>
```

```js
const form = document.querySelector("#signup");
const message = document.querySelector("#message");

form.addEventListener("submit", event => {
  event.preventDefault(); // stop page reload
  const { email, password } = Object.fromEntries(new FormData(form));

  if (!/\d/.test(password)) {
    message.textContent = "Password needs at least one number";
    return;
  }
  message.textContent = `Welcome, ${email}`;
});
```

Browser validation helps the user. The server must still validate all data.

---

## 25. Browser Storage

| Storage | Lifetime | Sent to server |
|---|---|---|
| `localStorage` | Until deleted | No |
| `sessionStorage` | Until the tab is closed | No |
| Cookies | Set by expiry date | Yes |
| IndexedDB | Until deleted, for large data | No |

```js
localStorage.setItem("theme", "dark");
console.log(localStorage.getItem("theme")); // "dark"

// Only strings are stored, so use JSON for objects
localStorage.setItem("user", JSON.stringify({ name: "Zoya" }));
const user = JSON.parse(localStorage.getItem("user") ?? "null");

localStorage.removeItem("theme");
localStorage.clear();
```

Do not store passwords or secret tokens here.

---

## 26. Fetch API

`fetch` sends HTTP requests. It rejects on network failure, but **not** on 404 or 500, so check `response.ok`.

```js
async function getPost(id) {
  const response = await fetch(`https://jsonplaceholder.typicode.com/posts/${id}`);
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return response.json();
}

async function createPost(data) {
  const response = await fetch("https://jsonplaceholder.typicode.com/posts", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(data),
    signal: AbortSignal.timeout(5000), // cancel after 5 seconds
  });
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return response.json();
}

getPost(1).then(post => console.log(post.title)).catch(console.error);
```

Methods: `GET` (read), `POST` (create), `PUT` (replace), `PATCH` (partly update), `DELETE` (remove).

---

## 27. Iterators and Generators

A **generator** (`function*`) can pause with `yield` and continue later.

```js
function* idMaker() {
  let id = 1;
  while (true) yield id++;
}
const gen = idMaker();
console.log(gen.next().value); // 1
console.log(gen.next().value); // 2

// Make your own object work with for...of
const range = {
  from: 1,
  to: 3,
  *[Symbol.iterator]() {
    for (let i = this.from; i <= this.to; i++) yield i;
  },
};
console.log([...range]); // [1, 2, 3]
```

---

## 28. Regular Expressions

A regular expression is a pattern for searching text.

| Pattern | Meaning |
|---|---|
| `\d` `\w` `\s` | digit, word character, space |
| `.` | any character except newline |
| `^` `$` | start, end |
| `*` `+` `?` | 0 or more, 1 or more, 0 or 1 |
| `{2,4}` | 2 to 4 times |
| `[abc]` `[^abc]` | one of, none of |
| `( )` | group |

Flags: `g` (all matches), `i` (ignore case), `m` (multi-line).

```js
console.log(/^\d{6}$/.test("560001"));       // true (6-digit PIN format)
console.log("a1b22".match(/\d+/g));          // ["1", "22"]
console.log("a   b".replace(/\s+/g, " "));   // "a b"

const m = "2026-12-23".match(/(?<year>\d{4})-(?<month>\d{2})-(?<day>\d{2})/);
console.log(m.groups.year); // "2026"
```

---

## 29. Useful Patterns

### Debounce

Run a function only after the user stops triggering it. Good for search boxes.

```js
function debounce(fn, ms) {
  let timer;
  return (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), ms);
  };
}
const search = debounce(text => console.log("Search:", text), 300);
search("j");
search("js"); // only this one runs
```

### Throttle

Run at most once in a time period. Good for scroll events.

```js
function throttle(fn, ms) {
  let last = 0;
  return (...args) => {
    const now = Date.now();
    if (now - last >= ms) {
      last = now;
      fn(...args);
    }
  };
}
```

### Memoization

Save results to avoid repeating work.

```js
function memoize(fn) {
  const cache = new Map();
  return n => {
    if (!cache.has(n)) cache.set(n, fn(n));
    return cache.get(n);
  };
}
const fib = memoize(n => (n < 2 ? n : fib(n - 1) + fib(n - 2)));
console.log(fib(40)); // 102334155
```

---

## 30. Best Practices and Common Mistakes

**Best practices**

- Use `const` first, `let` when needed, and avoid `var`.
- Use `===`, clear names and small functions.
- Handle errors in async code.
- Format with Prettier and check code with ESLint.
- Learn TypeScript after you are comfortable with JavaScript.

**Common mistakes**

```js
// 1. Missing return inside braces
const bad = [1, 2].map(n => { n * 2; });      // [undefined, undefined]
const good = [1, 2].map(n => n * 2);          // [2, 4]

// 2. var in loops
for (var i = 0; i < 3; i++) setTimeout(() => console.log(i)); // 3 3 3
for (let j = 0; j < 3; j++) setTimeout(() => console.log(j)); // 0 1 2

// 3. Comparing objects compares references
console.log([1] === [1]); // false

// 4. forEach does not wait for await. Use for...of or Promise.all
async function process(list) {
  for (const item of list) {
    await Promise.resolve(item);
  }
}
```

---

## 31. Mini Project: To-Do App

Save this as `todo.html` and open it in a browser. It uses the DOM, events, arrays and storage.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>To-Do App</title>
  <style>
    body { font-family: sans-serif; max-width: 400px; margin: 40px auto; }
    .done { text-decoration: line-through; color: gray; }
    li { display: flex; justify-content: space-between; margin: 8px 0; cursor: pointer; }
  </style>
</head>
<body>
  <h1>My Tasks</h1>
  <form id="form">
    <input id="input" placeholder="New task" required>
    <button>Add</button>
  </form>
  <ul id="list"></ul>

  <script>
    const form = document.querySelector("#form");
    const input = document.querySelector("#input");
    const list = document.querySelector("#list");
    let tasks = JSON.parse(localStorage.getItem("tasks") ?? "[]");

    function save() {
      localStorage.setItem("tasks", JSON.stringify(tasks));
      render();
    }

    function render() {
      list.replaceChildren();
      for (const task of tasks) {
        const li = document.createElement("li");
        const span = document.createElement("span");
        span.textContent = task.text;
        span.className = task.done ? "done" : "";
        span.onclick = () => { task.done = !task.done; save(); };

        const del = document.createElement("button");
        del.textContent = "Delete";
        del.onclick = () => {
          tasks = tasks.filter(t => t.id !== task.id);
          save();
        };

        li.append(span, del);
        list.append(li);
      }
    }

    form.addEventListener("submit", e => {
      e.preventDefault();
      const text = input.value.trim();
      if (!text) return;
      tasks.push({ id: Date.now(), text, done: false });
      input.value = "";
      save();
    });

    render();
  </script>
</body>
</html>
```

---

## 32. Interview Questions

**1. Difference between `==` and `===`?** `==` converts types before comparing. `===` does not.

**2. `null` vs `undefined`?** `undefined` means no value was assigned. `null` is an intentional empty value.

**3. What is a closure?** A function together with access to the variables of the scope where it was created.

**4. What is hoisting?** Declarations are processed before execution. `var` starts as `undefined`; `let` and `const` cannot be used before their line.

**5. `map` vs `forEach`?** `map` returns a new array. `forEach` returns `undefined`.

**6. Arrow vs normal function?** Arrows have no own `this` or `arguments` and cannot be used with `new`.

**7. What is event delegation?** One listener on a parent handles events from its children.

**8. Microtask vs task?** Promise callbacks (microtasks) run before timer callbacks (tasks).

**9. Shallow vs deep copy?** A shallow copy shares nested objects. A deep copy does not.

**10. `call`, `apply`, `bind`?** `call` and `apply` run the function now. `bind` returns a new function.

---

## 33. Practice Exercises

Try these yourself before reading the solutions.

1. Reverse a string.
2. Check whether a word is a palindrome.
3. Find the largest number in an array.
4. Count how often each letter appears.
5. Print FizzBuzz from 1 to 15.

### Solutions

```js
// 1
const reverse = s => [...s].reverse().join("");

// 2
const isPalindrome = s => s.toLowerCase() === reverse(s.toLowerCase());

// 3
const largest = arr => Math.max(...arr);

// 4
const countLetters = s =>
  [...s].reduce((acc, ch) => ({ ...acc, [ch]: (acc[ch] ?? 0) + 1 }), {});

// 5
for (let i = 1; i <= 15; i++) {
  const out = (i % 3 === 0 ? "Fizz" : "") + (i % 5 === 0 ? "Buzz" : "");
  console.log(out || i);
}

console.log(reverse("code"), isPalindrome("Madam"), largest([3, 9, 2]));
console.log(countLetters("hello"));
```

---

## Learning Roadmap

1. **Basics:** sections 1 to 8.
2. **Core:** sections 9 to 18.
3. **Async and browser:** sections 19 to 26.
4. **Advanced:** sections 27 to 33.
5. **Next:** Git, TypeScript, then React, Vue or Node.js.

**Reference:** [MDN Web Docs](https://developer.mozilla.org) is the best place to look up details.
