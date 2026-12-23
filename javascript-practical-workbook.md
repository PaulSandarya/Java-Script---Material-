# JavaScript Practical Workbook

Hands-on tasks for the same 33 topics as the complete guide.

## How to use

1. Read the task and try it yourself first.
2. Compare with the solution.
3. Do the **Your turn** exercise.

**Running the code:** save `js` examples as `practice.js` and run `node practice.js`, or paste them into the browser console one at a time (reload the page between practicals). Save `html` examples as `.html` files and open them in a browser. Practical 21 uses `.mjs` files with Node.js.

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
16. The this Keyword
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
31. Mini Project: Expense Tracker
32. Interview Coding Questions
33. Final Practice Challenge

---

## Practical 1: Introduction and Setup

**Task:** Print a short profile card using different console methods.

```js
const name = "Asha";
const course = "JavaScript";
console.log("=== Profile ===");
console.log("Name:", name);
console.log("Course:", course);
console.table([{ name, course }]);
```

**Your turn:** Add your city and the year you started learning.

---

## Practical 2: Variables

**Task:** Keep a shopping cart total. Decide which values change and which do not.

```js
const GST = 0.18;      // fixed
let total = 0;         // changes
total += 500;
total += 250;
const finalAmount = total + total * GST;
console.log(total, finalAmount); // 750 885
```

**Your turn:** Add a discount of 10% before tax.

---

## Practical 3: Data Types

**Task:** Print the type of many values.

```js
const values = ["hi", 10, 10n, true, undefined, null, [], {}, Symbol("id")];
for (const v of values) {
  let type = typeof v;
  if (v === null) type = "null";
  else if (Array.isArray(v)) type = "array";
  console.log(String(v), "->", type);
}
```

**Your turn:** Write a function `getType(value)` that returns the type name.

---

## Practical 4: Type Conversion

**Task:** Add prices that arrive as text, and skip invalid ones.

```js
const inputs = ["100", "45.5", "abc", "", "20"];
let sum = 0;
for (const text of inputs) {
  const n = Number(text);
  if (text.trim() === "" || Number.isNaN(n)) {
    console.log(`Skipped: "${text}"`);
    continue;
  }
  sum += n;
}
console.log("Sum:", sum); // Sum: 165.5
```

**Your turn:** Count how many values were skipped.

---

## Practical 5: Operators

**Task:** Split a restaurant bill between friends.

```js
const bill = 1250;
const people = 4;
const tip = undefined;

const totalBill = bill + (tip ?? 100);
const share = Math.floor(totalBill / people);
const remainder = totalBill % people;

console.log(share, remainder); // 337 2
console.log(share > 300 ? "Costly" : "Fine"); // Costly
```

**Your turn:** Set `tip` to 0 and compare `??` with `||`.

---

## Practical 6: Conditions

**Task:** Calculate a ticket price from age and day.

```js
function ticketPrice(age, day) {
  if (age < 0) return "Invalid age";
  let price;
  if (age < 5) price = 0;
  else if (age < 18 || age >= 60) price = 100;
  else price = 200;

  switch (day) {
    case "sat":
    case "sun":
      return price + (price > 0 ? 50 : 0);
    default:
      return price;
  }
}
console.log(ticketPrice(25, "mon")); // 200
console.log(ticketPrice(65, "sun")); // 150
console.log(ticketPrice(3, "sun"));  // 0
```

**Your turn:** Add a 20% student discount.

---

## Practical 7: Loops

**Task:** Print a multiplication table and a star pyramid.

```js
for (let i = 1; i <= 10; i++) console.log(`7 x ${i} = ${7 * i}`);

const rows = 4;
for (let r = 1; r <= rows; r++) {
  console.log(" ".repeat(rows - r) + "*".repeat(2 * r - 1));
}
```

**Your turn:** Print the pyramid upside down.

---

## Practical 8: Functions

**Task:** Build a calculator where each operation is a function.

```js
const operations = {
  "+": (a, b) => a + b,
  "-": (a, b) => a - b,
  "*": (a, b) => a * b,
  "/": (a, b) => (b === 0 ? "Cannot divide by zero" : a / b),
};
function calculate(a, op, b) {
  const fn = operations[op];
  return fn ? fn(a, b) : "Unknown operator";
}
console.log(calculate(10, "+", 5)); // 15
console.log(calculate(10, "/", 0)); // Cannot divide by zero
console.log(calculate(2, "^", 3));  // Unknown operator
```

**Your turn:** Add `%` and `**`.

---

## Practical 9: Scope, Hoisting and Closures

**Task:** Make a bank wallet whose balance cannot be changed directly.

```js
function createWallet(start = 0) {
  let balance = start; // private
  return {
    add(x) { balance += x; return balance; },
    spend(x) {
      if (x > balance) return "Not enough money";
      balance -= x;
      return balance;
    },
  };
}
const wallet = createWallet(100);
console.log(wallet.add(50));    // 150
console.log(wallet.spend(500)); // Not enough money
console.log(wallet.balance);    // undefined
```

**Your turn:** Keep a history of all transactions.

---

## Practical 10: Strings

**Task:** Turn a title into a URL slug and count vowels.

```js
const title = "  Learn JavaScript in 30 Days!  ";
const slug = title.trim().toLowerCase()
  .replace(/[^a-z0-9\s]/g, "")
  .split(/\s+/)
  .join("-");
console.log(slug); // learn-javascript-in-30-days

const vowels = [...slug].filter(c => "aeiou".includes(c)).length;
console.log(vowels); // 7
```

**Your turn:** Capitalise the first letter of every word in the title.

---

## Practical 11: Numbers, Math and Dates

**Task:** Calculate a loan EMI and the days left to a date.

```js
function emi(principal, yearlyRate, months) {
  const r = yearlyRate / 12 / 100;
  if (r === 0) return principal / months;
  const f = (1 + r) ** months;
  return (principal * r * f) / (f - 1);
}
console.log(emi(100000, 12, 12).toFixed(2)); // 8884.88

const daysBetween = (a, b) => Math.round((b - a) / 86_400_000);
const from = new Date("2026-12-23");
const to = new Date("2027-01-01");
console.log(daysBetween(from, to)); // 9
```

**Your turn:** Find the number of days until your birthday.

---

## Practical 12: Arrays

**Task:** Make a report from a list of products.

```js
const products = [
  { name: "Pen", price: 10, qty: 100 },
  { name: "Bag", price: 800, qty: 0 },
  { name: "Book", price: 250, qty: 20 },
];
const inStock = products.filter(x => x.qty > 0).map(x => x.name);
const stockValue = products.reduce((s, x) => s + x.price * x.qty, 0);
const byPrice = products.toSorted((a, b) => b.price - a.price);

console.log(inStock);        // [ 'Pen', 'Book' ]
console.log(stockValue);     // 6000
console.log(byPrice[0].name); // Bag
```

**Your turn:** Find the first product that is out of stock.

---

## Practical 13: Objects

**Task:** Count votes and find the winner.

```js
const votes = ["red", "blue", "red", "green", "red", "blue"];
const count = {};
for (const v of votes) count[v] = (count[v] ?? 0) + 1;

const [winner, total] = Object.entries(count)
  .sort((a, b) => b[1] - a[1])[0];
console.log(count);
console.log(winner, total); // red 3
```

**Your turn:** Handle a tie between two colours.

---

## Practical 14: Destructuring, Spread and Rest

**Task:** Merge user settings with defaults.

```js
const defaults = { theme: "light", size: 14, lang: "en" };
const userChoice = { theme: "dark" };

const { theme, ...rest } = { ...defaults, ...userChoice };
console.log(theme); // dark
console.log(rest);  // { size: 14, lang: 'en' }

const [best, second, ...others] = [98, 91, 85, 70];
console.log(best, second, others); // 98 91 [ 85, 70 ]
```

**Your turn:** Write a function that accepts an object and destructures it in the parameters.

---

## Practical 15: Map and Set

**Task:** Track student attendance.

```js
const entries = ["Ravi", "Sara", "Ravi", "John", "Sara", "Ravi"];
const present = new Set(entries);
const visits = new Map();
for (const n of entries) visits.set(n, (visits.get(n) ?? 0) + 1);

console.log([...present]);       // [ 'Ravi', 'Sara', 'John' ]
console.log(visits.get("Ravi")); // 3
```

**Your turn:** Find the students who came only once.

---

## Practical 16: The this Keyword

**Task:** Fix a method that loses `this`.

```js
const timer = {
  label: "Study",
  show() { return `Timer: ${this?.label}`; },
};
const lost = timer.show;
console.log(lost()); // Timer: undefined

const fixed = timer.show.bind(timer);
console.log(fixed()); // Timer: Study
console.log(timer.show.call({ label: "Break" })); // Timer: Break
```

**Your turn:** Fix it using an arrow function wrapper instead of `bind`.

---

## Practical 17: Prototypes and Classes

**Task:** Model a small library.

```js
class Book {
  #available = true;
  constructor(title) { this.title = title; }
  get available() { return this.#available; }
  borrow() {
    if (!this.#available) return `${this.title} is already taken`;
    this.#available = false;
    return `You borrowed ${this.title}`;
  }
  giveBack() { this.#available = true; }
}
class EBook extends Book {
  borrow() { return `${this.title} downloaded`; }
}
const books = [new Book("Gita"), new EBook("JS Guide")];
for (const b of books) console.log(b.borrow());
console.log(books[0].borrow()); // Gita is already taken
```

**Your turn:** Add a `Library` class with `add` and `find` methods.

---

## Practical 18: Error Handling

**Task:** Validate user data with a custom error.

```js
class InputError extends Error {
  constructor(message) {
    super(message);
    this.name = "InputError";
  }
}
function parseUser(json) {
  const data = JSON.parse(json);
  if (!data.name) throw new InputError("Name is required");
  return data;
}
for (const input of ['{"name":"Om"}', "{}", "oops"]) {
  try {
    console.log("OK:", parseUser(input).name);
  } catch (e) {
    console.log(e.name, "-", e.message);
  }
}
```

**Your turn:** Also check that `age` is a positive number.

---

## Practical 19: Asynchronous JavaScript

**Task:** Load several items in parallel and handle a failure.

```js
const load = (name, ms, fail = false) =>
  new Promise((resolve, reject) =>
    setTimeout(() => (fail ? reject(new Error(`${name} failed`)) : resolve(name)), ms));

async function main() {
  const results = await Promise.allSettled([
    load("users", 300),
    load("orders", 100, true),
  ]);
  for (const r of results) {
    console.log(r.status, r.value ?? r.reason.message);
  }
}
main();
```

**Your turn:** Write `retry(task, times)` that tries again after a failure.

---

## Practical 20: Event Loop

**Task:** Guess the output first, then run it.

```js
console.log("1");
setTimeout(() => console.log("2"), 0);
Promise.resolve().then(() => console.log("3"));
(async () => {
  console.log("4");
  await null;
  console.log("5");
})();
console.log("6");
// Output: 1 4 6 3 5 2
```

**Your turn:** Add one more `setTimeout` inside a `then` and predict the order.

---

## Practical 21: Modules

**Task:** Split a program into two files.

```js
// --- file: cart.mjs ---
export const items = [];
export function addItem(name, price) {
  items.push({ name, price });
}
export default function total() {
  return items.reduce((s, i) => s + i.price, 0);
}
```

**Your turn:** Create `main.mjs` with `import total, { addItem } from "./cart.mjs";`, add two items, print `total()` and run `node main.mjs`.

---

## Practical 22: DOM Manipulation

**Task:** Show a list from an array on a page.

```html
<ul id="list"></ul>
<p id="count"></p>
<script>
  const fruits = ["Mango", "Banana", "Guava"];
  const list = document.querySelector("#list");
  for (const f of fruits) {
    const li = document.createElement("li");
    li.textContent = f;
    list.append(li);
  }
  document.querySelector("#count").textContent = `Total: ${fruits.length}`;
</script>
```

**Your turn:** Highlight every second item.

---

## Practical 23: Events

**Task:** Build a click counter with reset.

```html
<h2 id="value">0</h2>
<button id="plus">+1</button>
<button id="reset">Reset</button>
<script>
  let count = 0;
  const value = document.querySelector("#value");
  const show = () => (value.textContent = count);
  document.querySelector("#plus").addEventListener("click", () => { count++; show(); });
  document.querySelector("#reset").addEventListener("click", () => { count = 0; show(); });
</script>
```

**Your turn:** Add a minus button that stops at zero.

---

## Practical 24: Forms and Validation

**Task:** Validate a mobile number and name.

```html
<form id="f">
  <input name="name" placeholder="Name" required>
  <input name="mobile" placeholder="10-digit mobile" required>
  <button>Submit</button>
</form>
<p id="msg"></p>
<script>
  const form = document.querySelector("#f");
  form.addEventListener("submit", e => {
    e.preventDefault();
    const { name, mobile } = Object.fromEntries(new FormData(form));
    const ok = /^\d{10}$/.test(mobile);
    document.querySelector("#msg").textContent =
      ok ? `Thanks, ${name}` : "Enter exactly 10 digits";
  });
</script>
```

**Your turn:** Add an email field and validate it.

---

## Practical 25: Browser Storage

**Task:** Save a note so that it stays after refresh.

```html
<textarea id="note" rows="6" cols="40" placeholder="Type here"></textarea>
<script>
  const note = document.querySelector("#note");
  note.value = localStorage.getItem("note") ?? "";
  note.addEventListener("input", () => localStorage.setItem("note", note.value));
</script>
```

**Your turn:** Add a Clear button.

---

## Practical 26: Fetch API

**Task:** Fetch users from a free test API.

```js
async function showUsers() {
  try {
    const res = await fetch("https://jsonplaceholder.typicode.com/users");
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    const users = await res.json();
    for (const u of users.slice(0, 3)) console.log(u.name, "-", u.email);
  } catch (error) {
    console.log("Could not load:", error.message);
  }
}
showUsers();
```

**Your turn:** Show the names on a web page with a loading message.

---

## Practical 27: Iterators and Generators

**Task:** Create pages from a long list.

```js
function* paginate(items, size) {
  for (let i = 0; i < items.length; i += size) {
    yield items.slice(i, i + size);
  }
}
for (const page of paginate([1, 2, 3, 4, 5], 2)) console.log(page);
// [1, 2]  [3, 4]  [5]
```

**Your turn:** Write a generator for the Fibonacci series.

---

## Practical 28: Regular Expressions

**Task:** Extract data from a sentence.

```js
const text = "Order #4521 and #9987, contact: help@shop.com";
console.log(text.match(/#\d+/g));                  // [ '#4521', '#9987' ]
console.log(text.match(/[\w.]+@[\w.]+\.\w+/)[0]);  // help@shop.com
console.log(text.replace(/\d/g, "*"));
```

**Your turn:** Check whether a password has a capital letter, a digit and 8 characters.

---

## Practical 29: Useful Patterns

**Task:** Compare a slow function with and without memoization.

```js
let calls = 0;
function memoize(fn) {
  const cache = new Map();
  return n => {
    if (!cache.has(n)) cache.set(n, fn(n));
    return cache.get(n);
  };
}
const slowSquare = n => { calls++; return n * n; };
const fast = memoize(slowSquare);
console.log(fast(9), fast(9), fast(9)); // 81 81 81
console.log("Real calls:", calls);      // Real calls: 1
```

**Your turn:** Use `debounce` on a search input.

---

## Practical 30: Best Practices and Common Mistakes

**Task:** Refactor poor code into clean code.

```js
// Before
var d = [5, 12, 20];
var r = [];
for (var i = 0; i < d.length; i++) {
  if (d[i] > 10) r.push(d[i] * 2);
}

// After
const scores = [5, 12, 20];
const doubledHighScores = scores.filter(s => s > 10).map(s => s * 2);
console.log(r, doubledHighScores); // [ 24, 40 ] [ 24, 40 ]
```

**Your turn:** Refactor one program you wrote earlier.

---

## Practical 31: Mini Project: Expense Tracker

**Task:** Join DOM, events, arrays and storage.

```html
<h2>Expenses: ₹<span id="total">0</span></h2>
<form id="f">
  <input name="title" placeholder="Title" required>
  <input name="amount" type="number" min="1" placeholder="Amount" required>
  <button>Add</button>
</form>
<ul id="list"></ul>
<script>
  let data = JSON.parse(localStorage.getItem("expenses") ?? "[]");
  const form = document.querySelector("#f");
  const list = document.querySelector("#list");

  function render() {
    list.replaceChildren(...data.map((item, i) => {
      const li = document.createElement("li");
      li.textContent = `${item.title}: ₹${item.amount} `;
      const btn = document.createElement("button");
      btn.textContent = "Delete";
      btn.onclick = () => { data.splice(i, 1); save(); };
      li.append(btn);
      return li;
    }));
    document.querySelector("#total").textContent =
      data.reduce((s, x) => s + x.amount, 0);
  }
  function save() {
    localStorage.setItem("expenses", JSON.stringify(data));
    render();
  }
  form.addEventListener("submit", e => {
    e.preventDefault();
    const { title, amount } = Object.fromEntries(new FormData(form));
    data.push({ title, amount: Number(amount) });
    form.reset();
    save();
  });
  render();
</script>
```

**Your turn:** Add categories and a filter.

---

## Practical 32: Interview Coding Questions

**Task:** Flatten a nested array without `flat()`, and find two numbers that add to a target.

```js
const flatten = arr =>
  arr.reduce((out, x) => out.concat(Array.isArray(x) ? flatten(x) : x), []);
console.log(flatten([1, [2, [3, [4]]]])); // [ 1, 2, 3, 4 ]

function twoSum(nums, target) {
  const seen = new Map();
  for (let i = 0; i < nums.length; i++) {
    const need = target - nums[i];
    if (seen.has(need)) return [seen.get(need), i];
    seen.set(nums[i], i);
  }
  return null;
}
console.log(twoSum([2, 7, 11, 15], 9)); // [ 0, 1 ]
```

**Your turn:** Check whether two words are anagrams.

---

## Practical 33: Final Practice Challenge

**Task:** Make a student result system using many topics together.

```js
const students = [
  { name: "Anu", marks: [80, 90, 85] },
  { name: "Bala", marks: [30, 45, 20] },
];
const report = students.map(({ name, marks }) => {
  const avg = marks.reduce((a, b) => a + b, 0) / marks.length;
  return { name, average: avg.toFixed(1), result: avg >= 40 ? "Pass" : "Fail" };
});
console.table(report);
// Anu 85.0 Pass, Bala 31.7 Fail
```

**Your turn:** Add ranking, grades and a search by name.
