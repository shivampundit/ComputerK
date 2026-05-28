# 🌐 Subject 9: Web Development Basics
### Lab Assistant (CSE/IT/CA) — Complete Theory Notes
> **Exam Type:** MCQ | Focus: HTML, CSS, JavaScript, DOM, databases

---

## 📑 Table of Contents
1. [Introduction to Web Development](#1-introduction-to-web-development)
2. [HTML — HyperText Markup Language](#2-html--hypertext-markup-language)
3. [CSS — Cascading Style Sheets](#3-css--cascading-style-sheets)
4. [JavaScript Fundamentals](#4-javascript-fundamentals)
5. [DOM Manipulation](#5-dom-manipulation)
6. [JavaScript Events](#6-javascript-events)
7. [Web Browsers & HTTP](#7-web-browsers--http)
8. [MySQL — Relational Database](#8-mysql--relational-database)
9. [MongoDB — NoSQL Database](#9-mongodb--nosql-database)
10. [MySQL vs MongoDB](#10-mysql-vs-mongodb)
11. [Quick-Fire MCQ Facts](#11-quick-fire-mcq-facts)

---

## 1. Introduction to Web Development

### Types of Web Development

| Type | Description | Technologies |
|---|---|---|
| **Frontend** | What user sees in browser | HTML, CSS, JavaScript |
| **Backend** | Server-side logic | PHP, Node.js, Python, Java |
| **Full-Stack** | Both frontend and backend | All of the above |
| **Database** | Store and retrieve data | MySQL, MongoDB, PostgreSQL |

### How a Web Page Works

```
User (Browser)
     │
     │── HTTP Request ──▶ Web Server
     │                      │
     │                      │── Queries Database
     │                      │◀── Database Response
     │                      │
     │◀── HTTP Response ─── │ (HTML + CSS + JS)
     │
Browser renders HTML/CSS/JS → User sees web page
```

---

## 2. HTML — HyperText Markup Language

### What is HTML?
The **standard markup language** for creating web pages. Defines the **structure** and **content**.

### Basic HTML Document Structure

```html
<!DOCTYPE html>          <!-- Document type declaration; HTML5 -->
<html lang="en">         <!-- Root element -->
  <head>                 <!-- Metadata (not visible) -->
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Page Title</title>    <!-- Browser tab title -->
    <link rel="stylesheet" href="style.css">  <!-- External CSS -->
  </head>
  <body>                 <!-- Visible content -->
    <h1>Main Heading</h1>
    <p>Paragraph text</p>
  </body>
</html>
```

### Common HTML Tags

| Tag | Description | Example |
|---|---|---|
| `<h1>` to `<h6>` | Headings (h1 = largest) | `<h1>Title</h1>` |
| `<p>` | Paragraph | `<p>Text here</p>` |
| `<a>` | Hyperlink (anchor) | `<a href="url">Click</a>` |
| `<img>` | Image (self-closing) | `<img src="pic.jpg" alt="description">` |
| `<br>` | Line break (self-closing) | `<br>` |
| `<hr>` | Horizontal rule (self-closing) | `<hr>` |
| `<div>` | Block-level container | `<div>content</div>` |
| `<span>` | Inline container | `<span>word</span>` |
| `<ul>` | Unordered list (bullets) | `<ul><li>Item</li></ul>` |
| `<ol>` | Ordered list (numbers) | `<ol><li>Item</li></ol>` |
| `<li>` | List item | `<li>Item</li>` |
| `<table>` | Table | See table tags below |
| `<form>` | HTML form | `<form action="..." method="POST">` |
| `<input>` | Input field (self-closing) | `<input type="text" name="name">` |
| `<button>` | Clickable button | `<button>Click me</button>` |
| `<strong>` | Bold (semantic importance) | `<strong>Important</strong>` |
| `<em>` | Italic (emphasis) | `<em>Emphasis</em>` |
| `<b>` | Bold (visual only) | `<b>Bold</b>` |
| `<i>` | Italic (visual only) | `<i>Italic</i>` |

### HTML Table Tags

```html
<table border="1">
  <thead>
    <tr><th>Name</th><th>Age</th></tr>
  </thead>
  <tbody>
    <tr><td>Alice</td><td>25</td></tr>
    <tr><td>Bob</td><td>30</td></tr>
  </tbody>
</table>
```

| Tag | Description |
|---|---|
| `<table>` | Defines table |
| `<tr>` | Table row |
| `<th>` | Table header cell (bold, centered) |
| `<td>` | Table data cell |
| `<thead>` | Header section |
| `<tbody>` | Body section |
| `colspan` | Span columns: `<td colspan="2">` |
| `rowspan` | Span rows: `<td rowspan="2">` |

### HTML Form & Input Types

```html
<form action="/submit" method="POST">
  <input type="text" placeholder="Name">
  <input type="email" placeholder="Email">
  <input type="password" placeholder="Password">
  <input type="number" min="1" max="100">
  <input type="checkbox" name="agree"> Agree
  <input type="radio" name="gender" value="male"> Male
  <input type="radio" name="gender" value="female"> Female
  <select name="country">
    <option value="in">India</option>
  </select>
  <textarea rows="4" cols="30"></textarea>
  <input type="submit" value="Submit">
  <input type="reset" value="Clear">
</form>
```

### HTML5 Semantic Tags

| Tag | Description |
|---|---|
| `<header>` | Page/section header |
| `<nav>` | Navigation links |
| `<main>` | Main content |
| `<section>` | Thematic section |
| `<article>` | Independent content |
| `<aside>` | Sidebar content |
| `<footer>` | Page/section footer |
| `<figure>` | Image with caption |
| `<figcaption>` | Caption for figure |
| `<audio>` | Audio content |
| `<video>` | Video content |
| `<canvas>` | Drawing surface for JS |

### Block vs Inline Elements

| Type | Takes Full Width | Can be on same line | Examples |
|---|---|---|---|
| **Block** | Yes | No | `<div>`, `<p>`, `<h1>–<h6>`, `<ul>`, `<table>` |
| **Inline** | No | Yes | `<span>`, `<a>`, `<img>`, `<strong>`, `<em>` |

---

## 3. CSS — Cascading Style Sheets

### What is CSS?
Defines the **presentation/styling** of HTML elements (colors, fonts, layout).

### CSS Syntax

```css
selector {
    property: value;
    property: value;
}

/* Example */
p {
    color: red;
    font-size: 16px;
    margin: 10px;
}
```

### Ways to Apply CSS

| Method | How | Priority |
|---|---|---|
| **Inline** | `style` attribute on element | Highest |
| **Internal** | `<style>` tag in `<head>` | Medium |
| **External** | Linked `.css` file | Lowest |

> Priority (specificity): Inline > ID > Class > Element

### CSS Selectors

| Selector | Syntax | Selects |
|---|---|---|
| **Element** | `p` | All `<p>` tags |
| **ID** | `#myId` | Element with id="myId" |
| **Class** | `.myClass` | Elements with class="myClass" |
| **Universal** | `*` | All elements |
| **Attribute** | `input[type="text"]` | Specific attribute value |
| **Descendant** | `div p` | All `<p>` inside `<div>` |
| **Child** | `div > p` | Direct child `<p>` of `<div>` |
| **Pseudo-class** | `a:hover` | State-based styling |
| **Pseudo-element** | `p::first-line` | Part of element |

### CSS Box Model

```
┌─────────────────────────────────────┐
│              MARGIN                  │  ← Outside space (transparent)
│  ┌───────────────────────────────┐  │
│  │           BORDER              │  │  ← Visible border
│  │  ┌─────────────────────────┐  │  │
│  │  │        PADDING          │  │  │  ← Inside space (inherits bg)
│  │  │  ┌───────────────────┐  │  │  │
│  │  │  │    CONTENT        │  │  │  │  ← Text, images, etc.
│  │  │  └───────────────────┘  │  │  │
│  │  └─────────────────────────┘  │  │
│  └───────────────────────────────┘  │
└─────────────────────────────────────┘

Total width = content + padding-left + padding-right + border-left + border-right + margin-left + margin-right
```

### CSS Layout: Flexbox

```css
.container {
    display: flex;            /* Enable flexbox */
    flex-direction: row;      /* row | column | row-reverse | column-reverse */
    justify-content: center;  /* Main axis: flex-start | center | flex-end | space-between | space-around */
    align-items: center;      /* Cross axis: flex-start | center | flex-end | stretch */
    flex-wrap: wrap;          /* Wrap items to next line */
    gap: 10px;                /* Space between items */
}
```

### CSS Layout: Grid

```css
.container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;  /* 3 equal columns */
    grid-template-rows: auto auto;        /* 2 rows */
    gap: 20px;
}
```

### CSS Common Properties

| Property | Description | Values |
|---|---|---|
| `color` | Text color | red, #fff, rgb(0,0,255) |
| `background-color` | Background | blue, #eee |
| `font-size` | Text size | 16px, 1.5em, 2rem |
| `font-weight` | Text thickness | normal, bold, 100–900 |
| `text-align` | Text alignment | left, center, right, justify |
| `margin` | Outer spacing | 10px, auto |
| `padding` | Inner spacing | 10px 20px (top/bottom left/right) |
| `border` | Border | 1px solid black |
| `width` / `height` | Dimensions | 100px, 50%, 100vw |
| `display` | Layout mode | block, inline, flex, grid, none |
| `position` | Positioning | static, relative, absolute, fixed, sticky |

---

## 4. JavaScript Fundamentals

### What is JavaScript?
A **client-side scripting language** that adds interactivity and dynamic behavior to web pages.

```html
<!-- Including JS in HTML -->
<script src="app.js"></script>   <!-- External -->
<script> /* inline JS */ </script>
```

### Variables

```javascript
var x = 10;     // Old way; function-scoped; avoid
let y = 20;     // Block-scoped; can reassign
const PI = 3.14; // Block-scoped; CANNOT reassign

// var has hoisting and function scope issues
// Prefer const by default; let when reassignment needed
```

### JavaScript Data Types

| Type | Example |
|---|---|
| **Number** | `42`, `3.14`, `NaN`, `Infinity` |
| **String** | `"hello"`, `'world'`, `` `template` `` |
| **Boolean** | `true`, `false` |
| **Null** | `null` (intentional absence) |
| **Undefined** | `undefined` (not initialized) |
| **Object** | `{name: "Alice", age: 25}` |
| **Array** | `[1, 2, 3]` |
| **Function** | `function() {}` |

### Operators & Type Coercion

```javascript
// == vs ===
5 == "5"   // true  (loose: type coercion)
5 === "5"  // false (strict: no type coercion — USE THIS)
null == undefined  // true (loose)
null === undefined // false (strict)
```

### Functions

```javascript
// Function Declaration
function add(a, b) {
    return a + b;
}

// Function Expression
const multiply = function(a, b) { return a * b; };

// Arrow Function (ES6)
const subtract = (a, b) => a - b;   // Short form
const square = n => n * n;          // Single param: no parentheses

// Default parameters
function greet(name = "World") {
    return `Hello, ${name}!`;  // Template literal
}
```

### JavaScript Objects

```javascript
const person = {
    name: "Alice",
    age: 25,
    greet: function() {
        return `Hi, I'm ${this.name}`;  // 'this' = current object
    }
};

// Access
person.name;         // Dot notation
person["age"];       // Bracket notation
person.greet();      // Call method
```

### Arrays

```javascript
const fruits = ["apple", "banana", "cherry"];

fruits.length;        // 3
fruits[0];            // "apple"
fruits.push("date");  // Add to end
fruits.pop();         // Remove from end
fruits.shift();       // Remove from beginning
fruits.unshift("avocado"); // Add to beginning
fruits.indexOf("banana");  // 1
fruits.includes("banana"); // true

// Array methods
fruits.map(f => f.toUpperCase());   // Transform each: ["APPLE",...]
fruits.filter(f => f.length > 5);  // Filter by condition: ["banana","cherry"]
fruits.reduce((acc, f) => acc + f, ""); // Accumulate: "applebananacherry"
fruits.forEach(f => console.log(f));    // Iterate (no return)
fruits.find(f => f.startsWith("b"));    // "banana"
fruits.sort();                           // Sort alphabetically
```

### ES6+ Features

| Feature | Description | Example |
|---|---|---|
| `let`/`const` | Block-scoped variables | `const x = 5` |
| **Arrow Functions** | Shorter function syntax | `(x) => x * 2` |
| **Template Literals** | String with expressions | `` `Hello, ${name}!` `` |
| **Destructuring** | Extract values from objects/arrays | `const {name, age} = person` |
| **Spread operator** | Expand iterable | `[...arr1, ...arr2]` |
| **Rest parameter** | Collect remaining args | `function(...args)` |
| **Default params** | Default argument values | `function(x = 0)` |
| **Promises** | Handle async operations | `fetch(url).then(r => r.json())` |
| **async/await** | Cleaner async syntax | `async function getData()` |
| **Modules** | import/export | `import { fn } from './module'` |
| **Classes** | OOP syntax | `class Animal { }` |

---

## 5. DOM Manipulation

### What is the DOM?
The **Document Object Model** — a tree representation of the HTML document that JavaScript can manipulate.

```
Document
└── html
    ├── head
    │   └── title
    └── body
        ├── h1
        ├── p
        └── div
            └── ul
                ├── li
                └── li
```

### Selecting Elements

```javascript
// By ID
const el = document.getElementById("myId");

// By Class Name
const els = document.getElementsByClassName("myClass"); // HTMLCollection

// By Tag Name
const paras = document.getElementsByTagName("p");

// CSS Selector (modern, recommended)
const el = document.querySelector("#myId");         // First match
const els = document.querySelectorAll(".myClass");   // All matches (NodeList)
```

### Modifying Elements

```javascript
const el = document.getElementById("title");

// Change content
el.textContent = "New Text";         // Text only (safe)
el.innerHTML = "<strong>Bold</strong>"; // HTML (careful with XSS!)

// Change styles
el.style.color = "red";
el.style.fontSize = "20px";

// Change attributes
el.setAttribute("class", "highlight");
el.getAttribute("href");
el.removeAttribute("disabled");

// Add/remove CSS classes
el.classList.add("active");
el.classList.remove("hidden");
el.classList.toggle("visible");
el.classList.contains("active"); // true/false
```

### Creating & Adding Elements

```javascript
// Create element
const newLi = document.createElement("li");
newLi.textContent = "New Item";

// Add to DOM
const ul = document.querySelector("ul");
ul.appendChild(newLi);           // Add at end
ul.insertBefore(newLi, ul.firstChild); // Add at beginning

// Remove element
ul.removeChild(newLi);
newLi.remove();  // Modern syntax
```

---

## 6. JavaScript Events

### Common Events

| Event | Description |
|---|---|
| `click` | Element clicked |
| `dblclick` | Element double-clicked |
| `mouseover` | Mouse enters element |
| `mouseout` | Mouse leaves element |
| `keydown` | Key pressed down |
| `keyup` | Key released |
| `submit` | Form submitted |
| `change` | Input value changed |
| `focus` | Element receives focus |
| `blur` | Element loses focus |
| `load` | Page/resource loaded |
| `resize` | Window resized |
| `scroll` | Page scrolled |

### Event Handling

```javascript
// Method 1: HTML attribute (avoid)
<button onclick="handleClick()">Click</button>

// Method 2: DOM property
button.onclick = function() { alert("Clicked!"); };

// Method 3: addEventListener (recommended)
button.addEventListener("click", function(event) {
    console.log("Clicked!", event.target);
    event.preventDefault();  // Stop default action (e.g., form submit)
    event.stopPropagation(); // Stop event bubbling
});
```

### Event Bubbling vs Capturing

```
Bubbling: Event propagates from CHILD → PARENT → ROOT
Capturing: Event propagates from ROOT → PARENT → CHILD

<div>           bubbling:  button → div → body
  <button/>     capturing: body → div → button (rare)
</div>

Default: Bubbling
```

---

## 7. Web Browsers & HTTP

### HTTP Request Methods

| Method | Description | Has Body |
|---|---|---|
| **GET** | Retrieve resource | No |
| **POST** | Submit data; create resource | Yes |
| **PUT** | Update entire resource | Yes |
| **PATCH** | Partially update resource | Yes |
| **DELETE** | Delete resource | No |
| **HEAD** | Like GET but response body only headers | No |
| **OPTIONS** | Describe communication options | No |

### HTTP Status Codes

| Range | Meaning | Examples |
|---|---|---|
| 1xx | Informational | 100 Continue |
| **2xx** | **Success** | **200 OK**, **201 Created**, 204 No Content |
| 3xx | Redirection | 301 Moved Permanently, 304 Not Modified |
| **4xx** | **Client Error** | **400 Bad Request**, **401 Unauthorized**, **403 Forbidden**, **404 Not Found** |
| **5xx** | **Server Error** | **500 Internal Server Error**, 503 Service Unavailable |

### Cookies vs LocalStorage vs SessionStorage

| Feature | Cookies | LocalStorage | SessionStorage |
|---|---|---|---|
| **Capacity** | ~4KB | ~5-10MB | ~5-10MB |
| **Expiry** | Set manually or session | Never (until cleared) | Tab/window closed |
| **Sent to server** | Yes (with every request) | No | No |
| **Access** | JS + Server | JS only | JS only |
| **Use** | Sessions, authentication | Preferences, cart | Temp form data |

---

## 8. MySQL — Relational Database

### What is MySQL?
Open-source **relational database management system (RDBMS)** using SQL.

### Key SQL Commands (MySQL)

```sql
-- Create database and table
CREATE DATABASE mydb;
USE mydb;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE,
    age INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- CRUD Operations
INSERT INTO users (name, email, age) VALUES ('Alice', 'alice@email.com', 25);

SELECT * FROM users;
SELECT name, age FROM users WHERE age > 20 ORDER BY name LIMIT 5;

UPDATE users SET age = 26 WHERE id = 1;

DELETE FROM users WHERE id = 1;

-- Joins
SELECT u.name, o.product
FROM users u
INNER JOIN orders o ON u.id = o.user_id;

-- Aggregate functions
SELECT COUNT(*), AVG(age), MAX(age), MIN(age) FROM users;
SELECT age, COUNT(*) FROM users GROUP BY age HAVING COUNT(*) > 1;
```

### MySQL Data Types

| Category | Types |
|---|---|
| **Integer** | INT, TINYINT, SMALLINT, MEDIUMINT, BIGINT |
| **Float** | FLOAT, DOUBLE, DECIMAL(p,s) |
| **String** | VARCHAR(n), CHAR(n), TEXT, LONGTEXT |
| **Date/Time** | DATE, TIME, DATETIME, TIMESTAMP, YEAR |
| **Other** | BOOLEAN (TINYINT 1), BLOB, ENUM |

### MySQL Indexes

```sql
-- Create index to speed up queries
CREATE INDEX idx_email ON users(email);

-- Primary key is automatically indexed
-- Composite index
CREATE INDEX idx_name_age ON users(name, age);
```

---

## 9. MongoDB — NoSQL Database

### What is MongoDB?
A **document-oriented NoSQL database** that stores data as JSON-like documents (BSON).

### Key Concepts

| MongoDB | SQL Equivalent |
|---|---|
| **Database** | Database |
| **Collection** | Table |
| **Document** | Row/Record |
| **Field** | Column |
| **_id** | Primary Key |
| **Embedded Document** | Foreign Key (denormalized) |

### MongoDB Document Example

```json
{
  "_id": ObjectId("507f1f77bcf86cd799439011"),
  "name": "Alice",
  "email": "alice@email.com",
  "age": 25,
  "address": {
    "city": "Mumbai",
    "zip": "400001"
  },
  "hobbies": ["reading", "coding"]
}
```

### MongoDB CRUD Operations

```javascript
// Connect to database
use myDatabase;  // Switch/create database

// CREATE
db.users.insertOne({ name: "Alice", age: 25 });
db.users.insertMany([{ name: "Bob" }, { name: "Charlie" }]);

// READ
db.users.find();                          // All documents
db.users.find({ age: { $gt: 20 } });      // age > 20
db.users.findOne({ name: "Alice" });      // First match
db.users.find().sort({ age: 1 });         // Sort ascending
db.users.find().limit(5);                 // First 5
db.users.find({}, { name: 1, age: 1 });   // Projection

// UPDATE
db.users.updateOne(
    { name: "Alice" },                    // Filter
    { $set: { age: 26 } }                // Update
);
db.users.updateMany({ age: { $lt: 18 } }, { $set: { category: "minor" } });

// DELETE
db.users.deleteOne({ name: "Alice" });
db.users.deleteMany({ age: { $lt: 18 } });

// Aggregation
db.users.aggregate([
    { $match: { age: { $gt: 20 } } },
    { $group: { _id: "$city", total: { $sum: 1 } } },
    { $sort: { total: -1 } }
]);
```

### MongoDB Query Operators

| Operator | Meaning | Example |
|---|---|---|
| `$gt` | Greater than | `{ age: { $gt: 18 } }` |
| `$lt` | Less than | `{ age: { $lt: 65 } }` |
| `$gte` | Greater than or equal | `{ age: { $gte: 18 } }` |
| `$lte` | Less than or equal | — |
| `$ne` | Not equal | `{ status: { $ne: "inactive" } }` |
| `$in` | In array | `{ age: { $in: [20, 25, 30] } }` |
| `$and` | Logical AND | `{ $and: [ {age: {$gt:18}}, {name: "Alice"} ] }` |
| `$or` | Logical OR | `{ $or: [ {age: 25}, {age: 30} ] }` |
| `$not` | Logical NOT | `{ age: { $not: { $gt: 18 } } }` |

---

## 10. MySQL vs MongoDB

| Feature | MySQL (Relational) | MongoDB (NoSQL) |
|---|---|---|
| **Data Model** | Tables (rows & columns) | Documents (JSON/BSON) |
| **Schema** | Fixed (predefined) | Flexible (dynamic) |
| **Query Language** | SQL | MongoDB Query Language (MQL) |
| **Joins** | Yes (powerful joins) | No joins (embedded docs) |
| **ACID** | Full ACID support | ACID (per-doc; multi-doc in v4+) |
| **Scaling** | Vertical (scale up) | Horizontal (scale out — sharding) |
| **Performance** | Good for complex queries | Good for read/write at scale |
| **Relationships** | Foreign keys, normalization | Embedding or referencing |
| **Use Case** | Structured data, transactions | Unstructured/flexible data, scale |
| **Best For** | Banking, e-commerce | Social media, IoT, catalogs |
| **Examples** | MySQL, PostgreSQL, Oracle | MongoDB, CouchDB |

### When to Use Which?

| Scenario | Choose |
|---|---|
| Financial transactions, complex relationships | MySQL |
| Rapidly changing data structure | MongoDB |
| Need for complex multi-table queries | MySQL |
| High-volume write operations | MongoDB |
| Data has clear structure | MySQL |
| Semi-structured/nested data | MongoDB |

---

## 11. Quick-Fire MCQ Facts

| # | Fact |
|---|---|
| 1 | HTML = structure; CSS = presentation/styling; JS = behavior/interactivity |
| 2 | `<!DOCTYPE html>` declares HTML5 document |
| 3 | `<head>` contains metadata (not visible); `<body>` contains visible content |
| 4 | `<div>` is block-level; `<span>` is inline |
| 5 | HTML5 semantic tags: header, nav, main, section, article, aside, footer |
| 6 | CSS Box Model: content → padding → border → margin |
| 7 | CSS specificity: Inline > ID (#) > Class (.) > Element |
| 8 | `display: flex` and `display: grid` are modern CSS layout systems |
| 9 | `let` and `const` are block-scoped; `var` is function-scoped |
| 10 | `===` is strict equality (no type coercion); `==` is loose equality |
| 11 | DOM: Document Object Model; tree structure of HTML |
| 12 | `document.getElementById()` selects element by ID |
| 13 | `addEventListener` is the recommended way to add events |
| 14 | Event bubbling: child → parent; Event capturing: parent → child |
| 15 | HTTP GET = retrieve; POST = create; PUT = update; DELETE = delete |
| 16 | HTTP 200 = OK; 404 = Not Found; 500 = Server Error; 401 = Unauthorized |
| 17 | Cookies sent with every HTTP request; LocalStorage is not |
| 18 | MySQL = relational (tables); MongoDB = NoSQL (documents/JSON) |
| 19 | MongoDB: database → collection → document (vs SQL: database → table → row) |
| 20 | MongoDB `_id` is the primary key (auto-created ObjectId) |
| 21 | SQL: `WHERE` filters rows; `HAVING` filters grouped results |
| 22 | Arrow functions (`=>`) don't have their own `this` |
| 23 | Template literals use backticks: `` `Hello, ${name}!` `` |
| 24 | `innerHTML` can inject HTML; use `textContent` to avoid XSS |
| 25 | MongoDB horizontal scaling via sharding; MySQL scales vertically |

---

*Subject 9 Complete | Next: Software & Hardware Tools*
