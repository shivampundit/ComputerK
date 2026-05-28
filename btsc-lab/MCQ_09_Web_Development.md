# 🌐 MCQ Practice — Subject 9: Web Development
### Lab Assistant (CSE/IT/CA) Competitive Exam
> **60 Questions | All Topics Covered | With Detailed Explanations**

---

**Q1.** What does HTML stand for?

- A) Hyper Text Markup Language
- B) High Text Machine Language
- C) Hyper Transfer Markup Language
- D) Hosted Text Markup Layout

**Answer: A**
**Explanation:** HTML (HyperText Markup Language) is the standard language for structuring and presenting web content. HTML uses "markup" — tags like `<h1>`, `<p>`, `<div>`, `<a>` — to define the structure and meaning of content. The `<!DOCTYPE html>` declaration specifies the document type. HTML5 is the current standard.

---

**Q2.** What is the purpose of `<!DOCTYPE html>` at the beginning of an HTML file?

- A) Define the page title
- B) Tell the browser to render the document in standards-compliant mode (HTML5)
- C) Include external CSS files
- D) Define the character encoding

**Answer: B**
**Explanation:** `<!DOCTYPE html>`: HTML5 doctype declaration. Tells the browser that this document uses HTML5 and should render in "standards mode" (correct behavior). Without it, browsers may render in "quirks mode" (for old websites), causing layout inconsistencies. Must be the very first line of any HTML document.

---

**Q3.** Which HTML tag creates a hyperlink?

- A) `<link>`
- B) `<a>`
- C) `<href>`
- D) `<url>`

**Answer: B**
**Explanation:** `<a href="url">Link text</a>` — anchor tag creates hyperlinks. `href` attribute specifies the destination URL. `target="_blank"` opens in new tab. `<link>` is used in `<head>` to link external resources (CSS). Relative URL: `href="about.html"` (same site). Absolute URL: `href="https://www.google.com"`.

---

**Q4.** What is the difference between `<div>` and `<span>`?

- A) `<div>` is for text only; `<span>` for media
- B) `<div>` is a block-level element; `<span>` is an inline element
- C) Both are identical — just different names
- D) `<span>` is deprecated in HTML5

**Answer: B**
**Explanation:** `<div>`: Block-level container — starts on new line, takes full available width. Used for sections/layouts. `<span>`: Inline container — stays within the text flow, only as wide as content. Used for styling parts of text. HTML5 semantic alternatives to `<div>`: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`.

---

**Q5.** Which HTML5 semantic tag is appropriate for the main navigation menu?

- A) `<menu>`
- B) `<nav>`
- C) `<navigation>`
- D) `<header>`

**Answer: B**
**Explanation:** HTML5 semantic tags improve accessibility and SEO by providing meaning: `<header>` (introductory content), `<nav>` (navigation links), `<main>` (main content), `<article>` (standalone content), `<section>` (themed grouping), `<aside>` (sidebar), `<footer>` (footer content). Screen readers and search engines understand semantic tags better than `<div>` everywhere.

---

**Q6.** In HTML, which input type creates a checkbox?

- A) `<input type="check">`
- B) `<input type="tick">`
- C) `<input type="checkbox">`
- D) `<input type="bool">`

**Answer: C**
**Explanation:** HTML form input types: `text` (single line), `password` (hidden text), `email` (email validation), `number`, `checkbox`, `radio` (select one from group), `submit` (button), `file` (upload), `date`, `range` (slider), `hidden` (not shown to user), `tel` (phone), `color`. HTML5 added many new input types.

---

**Q7.** What is the CSS Box Model?

- A) A 3D model for animating CSS elements
- B) Model describing how elements are laid out: content → padding → border → margin
- C) A JavaScript model for CSS manipulation
- D) CSS grid layout system

**Answer: B**
**Explanation:** CSS Box Model: Every HTML element is a rectangular box consisting of (inside-out): **Content** (actual text/image), **Padding** (space inside border, transparent, background-colored), **Border** (surrounds padding), **Margin** (transparent space outside border, between elements). Total width = content + padding-left/right + border-left/right + margin-left/right.

---

**Q8.** In CSS, what does `box-sizing: border-box` do?

- A) Adds a box shadow to elements
- B) Makes `width` and `height` include padding and border (instead of just content)
- C) Creates a border around the box model
- D) Limits element size to its border

**Answer: B**
**Explanation:** Default (`content-box`): `width` = content only; padding/border add to total size. `border-box`: `width` includes content + padding + border — total element size IS the specified width. Much more intuitive. Best practice: `* { box-sizing: border-box; }` — apply to all elements. Makes layout calculations predictable.

---

**Q9.** What is CSS specificity?

- A) CSS feature for GPU-accelerated animations
- B) Rules determining which CSS rule applies when multiple rules match the same element
- C) The specific browser version a CSS feature supports
- D) CSS speed optimization technique

**Answer: B**
**Explanation:** Specificity order (highest wins): Inline styles (1000) > ID selectors `#id` (100) > Class/pseudo-class/attribute `[attr]` (10) > Element/pseudo-element selectors `div` (1). Same specificity → last rule wins (cascade). `!important` overrides all (avoid abuse). Calculate: count IDs, classes, elements in selector.

---

**Q10.** What is CSS Flexbox used for?

- A) Creating 3D transforms
- B) One-dimensional layout — align items in a row or column with flexible sizing
- C) Styling text content
- D) Creating CSS animations

**Answer: B**
**Explanation:** Flexbox (Flexible Box Layout): One-dimensional layout (row OR column at a time). `display: flex` on parent. Key properties: `flex-direction` (row/column), `justify-content` (main axis alignment: flex-start, center, space-between), `align-items` (cross-axis: center, stretch), `flex-wrap`, `gap`. Child: `flex: 1` (grow to fill space).

---

**Q11.** CSS Grid differs from Flexbox in that:

- A) Grid is older than Flexbox
- B) Grid is two-dimensional (rows AND columns simultaneously); Flexbox is one-dimensional
- C) Flexbox supports more browsers
- D) Grid is only for navigation menus

**Answer: B**
**Explanation:** CSS Grid: Two-dimensional layout — control both rows and columns simultaneously. `display: grid`, `grid-template-columns`, `grid-template-rows`, `gap`. Ideal for page-level layouts. Flexbox: One-dimensional — row OR column at a time. Ideal for component-level layouts (nav bar, card rows). Use Grid for layout, Flexbox for alignment within components.

---

**Q12.** What does `position: absolute` do in CSS?

- A) Positions element at absolute coordinates from the viewport always
- B) Removes element from normal flow; positioned relative to nearest positioned ancestor (not `static`)
- C) Positions element relative to its normal position
- D) Makes element position fixed during scroll

**Answer: B**
**Explanation:** CSS positioning: `static` (default, normal flow), `relative` (offset from normal position, stays in flow), `absolute` (removed from flow, positioned relative to nearest non-static ancestor), `fixed` (removed from flow, positioned relative to viewport — stays during scroll), `sticky` (relative until scroll threshold, then fixed).

---

**Q13.** In JavaScript, what is the difference between `var`, `let`, and `const`?

- A) They all behave identically in modern JavaScript
- B) `var`: function-scoped, hoisted; `let`: block-scoped, not hoisted to usable state; `const`: block-scoped, cannot be reassigned
- C) `let` and `const` are only for React; `var` is for regular JS
- D) `const` makes objects completely immutable

**Answer: B**
**Explanation:** `var`: Function-scoped, hoisted (declared at top of function), can be re-declared. Avoid in modern JS. `let`: Block-scoped `{}`, not usable before declaration (TDZ), can be reassigned. `const`: Block-scoped, must be initialized, cannot be reassigned (but object/array contents CAN be mutated). Best practice: Use `const` by default, `let` when reassignment needed.

---

**Q14.** What is "hoisting" in JavaScript?

- A) Moving HTML elements to the top of the page
- B) JavaScript's behavior of moving variable and function declarations to the top of their scope during compilation
- C) A performance technique for pre-loading resources
- D) A method to load scripts asynchronously

**Answer: B**
**Explanation:** Hoisting: JS moves declarations (not initializations) to the top of their scope during the compilation phase. `var x;` is hoisted (but value is `undefined` until assignment). Function declarations are fully hoisted (can call before declaration). `let`/`const` are hoisted but not initialized — accessing before declaration = ReferenceError (Temporal Dead Zone).

---

**Q15.** What is the DOM in JavaScript?

- A) Data Object Model — for database interaction
- B) Document Object Model — tree representation of an HTML document that JavaScript can manipulate
- C) Dynamic Object Method — for creating objects
- D) Declared Output Markup — for rendering HTML

**Answer: B**
**Explanation:** DOM (Document Object Model): Programming interface for HTML/XML documents. Represents the document as a tree of nodes (Element, Text, Attribute). JavaScript can manipulate DOM: change content, style, structure, add/remove elements, respond to events. `document.getElementById()`, `document.querySelector()`, `element.innerHTML`, `element.style`.

---

**Q16.** What does `document.querySelector("#main")` select?

- A) All elements with class "main"
- B) The first element with the ID "main"
- C) All elements inside main
- D) The element with name "main"

**Answer: B**
**Explanation:** `document.querySelector(selector)`: Returns the FIRST element matching the CSS selector. `#main` = ID selector (ID "main"). `.card` = class selector. `div` = element selector. `querySelectorAll()` returns all matching elements (NodeList). `getElementById("main")` is slightly faster for ID lookups. `#` = ID, `.` = class in CSS selectors.

---

**Q17.** What is the difference between `innerHTML` and `textContent`?

- A) `innerHTML` is for block elements; `textContent` for inline
- B) `innerHTML` sets/gets HTML including tags; `textContent` sets/gets plain text only (safer, no XSS risk)
- C) `textContent` is deprecated; use `innerHTML`
- D) There is no difference

**Answer: B**
**Explanation:** `innerHTML`: Gets/sets HTML content including tags. `element.innerHTML = "<b>Bold</b>"` renders bold text. Security risk: Never use `innerHTML` with user input (XSS attack). `textContent`: Gets/sets plain text — HTML tags are treated as literal text. Safer. `innerText`: Like `textContent` but aware of CSS styling (respects hidden elements).

---

**Q18.** Which JavaScript method adds an event listener to an element?

- A) `element.onEvent()`
- B) `element.attachEvent()`
- C) `element.addEventListener(event, callback)`
- D) `element.listenFor()`

**Answer: C**
**Explanation:** `element.addEventListener("click", function() {...})` — modern, preferred way. Allows multiple listeners for same event. `element.onclick = function(){}` — older, allows only one listener. Common events: `click`, `mouseover`, `mouseout`, `keydown`, `keyup`, `submit`, `load`, `DOMContentLoaded`, `change`, `input`, `focus`, `blur`.

---

**Q19.** What is event bubbling in JavaScript?

- A) Events that cause browser freezes
- B) When an event triggered on a child element propagates up through ancestor elements
- C) Multiple events firing simultaneously
- D) Events that bubble (repeat) at fixed intervals

**Answer: B**
**Explanation:** Event propagation phases: 1) Capture (event goes down from document to target), 2) Target (event at target element), 3) Bubble (event bubbles up from target to document). By default, handlers fire in bubble phase. Stop bubbling: `event.stopPropagation()`. Event delegation: Attach one handler to parent to handle events from many children (efficient).

---

**Q20.** What does `event.preventDefault()` do?

- A) Stops event from bubbling
- B) Prevents the default browser behavior for the event (e.g., prevent form submission, prevent link navigation)
- C) Prevents all events on the element
- D) Removes the event listener

**Answer: B**
**Explanation:** `event.preventDefault()`: Stops the browser's default action for the event. Examples: Prevent form from submitting to server (validate first), prevent `<a>` from navigating, prevent right-click menu. Does NOT stop event propagation (use `stopPropagation()` for that). Often used in form validation or single-page app navigation.

---

**Q21.** Which HTTP method is typically used to RETRIEVE data from a server?

- A) POST
- B) PUT
- C) GET
- D) DELETE

**Answer: C**
**Explanation:** HTTP methods: `GET` (retrieve resource, no body, idempotent, cached), `POST` (create resource, has body, not idempotent), `PUT` (update/replace, idempotent), `PATCH` (partial update), `DELETE` (delete resource). RESTful APIs: GET /users (list), GET /users/1 (get one), POST /users (create), PUT /users/1 (update), DELETE /users/1 (delete).

---

**Q22.** What HTTP status code means "Not Found"?

- A) 200
- B) 301
- C) 403
- D) 404

**Answer: D**
**Explanation:** HTTP status codes: 2xx (Success): 200 OK, 201 Created, 204 No Content. 3xx (Redirect): 301 Moved Permanently, 302 Found, 304 Not Modified. 4xx (Client Error): 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 405 Method Not Allowed, 422 Unprocessable Entity. 5xx (Server Error): 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable.

---

**Q23.** What is a "cookie" in web development?

- A) A web caching mechanism
- B) Small text file stored on client's browser, sent with every HTTP request to the same domain
- C) Server-side session storage
- D) Encrypted password storage

**Answer: B**
**Explanation:** Cookie: Small piece of data (key=value) stored in browser, sent with every HTTP request to the same domain. Uses: Session ID (authentication), user preferences, tracking. Attributes: `HttpOnly` (no JS access, prevents XSS), `Secure` (HTTPS only), `SameSite` (CSRF protection), `Expires/Max-Age` (expiration). GDPR requires consent for non-essential cookies.

---

**Q24.** What is the difference between `localStorage` and `sessionStorage`?

- A) `localStorage` is for server; `sessionStorage` for client
- B) `localStorage` persists until explicitly deleted; `sessionStorage` is cleared when the browser tab/window is closed
- C) `sessionStorage` has larger capacity than `localStorage`
- D) Both are automatically sent with HTTP requests

**Answer: B**
**Explanation:** Both are Web Storage API (client-side, not sent to server automatically, ~5-10MB). `localStorage`: Persists indefinitely (even after browser restart) until explicitly cleared or deleted by code. `sessionStorage`: Cleared when the browser tab/window is closed. Cookies: Sent to server with every request, smaller limit (~4KB), have expiration date.

---

**Q25.** In JavaScript, what does `===` check?

- A) Assignment
- B) Loose equality (with type coercion)
- C) Strict equality (value AND type, no coercion)
- D) Reference equality for objects

**Answer: C**
**Explanation:** `===` (strict equality): True only if both value AND type match. `5 === 5` → true; `"5" === 5` → false (different types). `==` (loose equality): Type coercion applied first. `"5" == 5` → true; `null == undefined` → true; `0 == false` → true. Best practice: Always use `===` to avoid unexpected coercion.

---

**Q26.** What is an arrow function in JavaScript (ES6)?

- A) A function that returns an arrow
- B) Shorter function syntax: `(params) => expression`; does not have its own `this`
- C) A function that points to another function
- D) A function for array manipulation only

**Answer: B**
**Explanation:** Arrow function (ES6): Concise syntax for functions. `const add = (a, b) => a + b;` Key differences: No own `this` binding (inherits `this` from enclosing scope — fixes callback `this` issues). No `arguments` object. Cannot be used as constructor. Implicit return for single expression. Used in: array methods, callbacks, event handlers.

---

**Q27.** Which array method transforms each element and returns a new array?

- A) `forEach()`
- B) `filter()`
- C) `map()`
- D) `reduce()`

**Answer: C**
**Explanation:** JavaScript array methods: `map(fn)` — transforms each element, returns new array of same length. `filter(fn)` — returns new array with elements where fn returns true. `reduce(fn, initial)` — reduces array to single value. `forEach(fn)` — iterates, returns undefined (no new array). `find(fn)` — returns first matching element. `some(fn)` — true if any element matches.

---

**Q28.** What is a JavaScript Promise?

- A) A synchronous function that guarantees result
- B) An object representing the eventual completion/failure of an asynchronous operation
- C) A way to declare constant values
- D) A method for storing data

**Answer: B**
**Explanation:** Promise: Represents an async operation's eventual result. States: pending → fulfilled or rejected. `promise.then(onSuccess).catch(onError).finally(always)`. Replaces callback hell. `async/await` makes Promises readable: `const data = await fetch(url)`. Promise.all([p1,p2]) — wait for all. Promise.race([p1,p2]) — first to settle wins.

---

**Q29.** What is the purpose of `async/await` in JavaScript?

- A) Make code run asynchronously always
- B) Syntactic sugar over Promises making asynchronous code look and behave more like synchronous code
- C) Await multiple threads simultaneously
- D) Asynchronous CSS animations

**Answer: B**
**Explanation:** `async/await` (ES2017): `async` function always returns a Promise. `await` pauses execution inside async function until Promise resolves. Eliminates `.then()` chaining. Error handling: `try/catch` around `await`. Makes async code readable like synchronous. Use `Promise.all([await1, await2])` to run parallel requests instead of sequential `await`.

---

**Q30.** What does CSS `display: none` do?

- A) Makes element transparent (invisible but still occupies space)
- B) Removes element from the layout (hidden AND takes no space)
- C) Hides only the text content
- D) Moves element off-screen

**Answer: B**
**Explanation:** `display: none`: Element is removed from the document flow — invisible and takes NO space. `visibility: hidden`: Element is invisible but still occupies space (layout unchanged). `opacity: 0`: Transparent but interactive and takes space. For accessibility: Use `display:none` or `visibility:hidden` to truly hide from screen readers.

---

**Q31.** What is the CSS `:hover` pseudo-class?

- A) A class applied to hovered links only
- B) A pseudo-class that applies styles when the user's cursor is over the element
- C) A CSS filter for hover effects
- D) A JavaScript event equivalent

**Answer: B**
**Explanation:** Pseudo-classes select elements in a specific state: `:hover` (cursor over element), `:focus` (element has keyboard focus), `:active` (being clicked), `:first-child`, `:last-child`, `:nth-child(n)`, `:checked` (checkbox/radio checked), `:disabled`, `:visited` (visited link), `:not(selector)`. Pseudo-elements: `::before`, `::after`, `::first-line`.

---

**Q32.** In SQL, what does `JOIN` do?

- A) Combines columns from one table
- B) Combines rows from two or more tables based on a related column
- C) Joins separate database files
- D) Merges duplicate rows

**Answer: B**
**Explanation:** SQL JOIN types: `INNER JOIN` (only matching rows from both tables), `LEFT JOIN` (all rows from left table + matched from right, NULL if no match), `RIGHT JOIN` (all from right + matched from left), `FULL OUTER JOIN` (all rows from both tables), `CROSS JOIN` (cartesian product). `ON table1.id = table2.foreign_key` specifies join condition.

---

**Q33.** What is the SQL `GROUP BY` clause used for?

- A) Grouping query results by a filter condition
- B) Grouping rows that have the same values in specified columns to apply aggregate functions
- C) Ordering results by a group
- D) Grouping SQL statements into transactions

**Answer: B**
**Explanation:** `GROUP BY`: Used with aggregate functions (COUNT, SUM, AVG, MAX, MIN) to group rows sharing same values. Example: `SELECT dept, COUNT(*) FROM employees GROUP BY dept` — count of employees per department. `HAVING` filters groups (like `WHERE` but for grouped results): `HAVING COUNT(*) > 5`. `WHERE` filters before grouping; `HAVING` filters after.

---

**Q34.** What is `AUTO_INCREMENT` in MySQL?

- A) Automatically updates records when related data changes
- B) Automatically generates a unique integer value for a column (usually primary key) with each new row
- C) Automatically creates indexes
- D) Automatically backs up data

**Answer: B**
**Explanation:** `AUTO_INCREMENT` in MySQL: Column attribute that automatically generates incrementing unique integers. Typically used on primary key: `id INT AUTO_INCREMENT PRIMARY KEY`. Starting value: 1 by default. Inserting without specifying id → MySQL assigns next value. Equivalent in PostgreSQL: `SERIAL` or `GENERATED ALWAYS AS IDENTITY`.

---

**Q35.** What is the difference between `VARCHAR` and `CHAR` in SQL?

- A) `CHAR` stores more data
- B) `VARCHAR(n)`: variable-length string (uses only needed space up to n). `CHAR(n)`: fixed-length (always n chars, padded with spaces)
- C) `CHAR` is for single characters only
- D) They are identical in MySQL

**Answer: B**
**Explanation:** `CHAR(10)`: Always stores exactly 10 characters (padded with spaces). Fixed length — slightly faster for fixed-size data. `VARCHAR(255)`: Variable — only uses as much space as needed + 1-2 bytes for length. Better for variable-length strings. Use `CHAR` for fixed-size: country codes, fixed-format codes. Use `VARCHAR` for names, emails, descriptions.

---

**Q36.** What is a PRIMARY KEY in SQL?

- A) The most important field in a table
- B) A column that uniquely identifies each row; cannot be NULL, values must be unique
- C) The first column in any table
- D) An encrypted column for security

**Answer: B**
**Explanation:** Primary Key: Uniquely identifies each record in a table. Properties: Unique (no duplicates), Not NULL, each table can have only ONE primary key. Can be single column or composite (multiple columns). Foreign Key: Column referencing the primary key of another table (establishes relationships). `FOREIGN KEY (customer_id) REFERENCES customers(id)`.

---

**Q37.** What does SQL `INNER JOIN` return?

- A) All rows from the left table
- B) All rows from both tables regardless of matching
- C) Only rows where there is a match in BOTH tables
- D) Rows that don't match in either table

**Answer: C**
**Explanation:** `INNER JOIN` (or just `JOIN`): Returns only rows where the join condition is TRUE in both tables. Unmatched rows from either table are excluded. Most commonly used join. `LEFT JOIN` preserves all rows from the left table, NULLs for missing right table values. Use LEFT JOIN when you want all records from one table regardless of matches.

---

**Q38.** What is MongoDB?

- A) A SQL-based database from Microsoft
- B) A NoSQL document-oriented database storing data as JSON-like BSON documents
- C) A MongoDB memory optimization technique
- D) A MongoDB JavaScript library

**Answer: B**
**Explanation:** MongoDB: Leading NoSQL document database. Stores data as BSON (Binary JSON) documents in collections (instead of rows in tables). Schema-flexible (each document can have different fields). Horizontally scalable. Good for: unstructured data, rapid development, flexible schemas. CRUD: `insertOne()`, `findOne()`, `updateOne()`, `deleteOne()`.

---

**Q39.** In MongoDB, what is a collection?

- A) A group of MongoDB databases
- B) Equivalent to a table in relational databases — a grouping of MongoDB documents
- C) An array field within a document
- D) A set of MongoDB indexes

**Answer: B**
**Explanation:** MongoDB terminology vs SQL: Collection ≈ Table, Document ≈ Row, Field ≈ Column, Embedded document ≈ Join, `_id` ≈ Primary key. Collections don't enforce schema by default. Documents in the same collection can have different fields. MongoDB is schema-flexible (though Schema validation can be added). No fixed relationships between collections.

---

**Q40.** In MongoDB, `$gt` in a query means:

- A) Group total
- B) Greater than — used in query conditions
- C) Get total
- D) Go to (navigation operator)

**Answer: B**
**Explanation:** MongoDB query operators: `$gt` (greater than), `$gte` (>=), `$lt` (less than), `$lte` (<=), `$eq` (equal), `$ne` (not equal), `$in` ([array of values]), `$nin` (not in array), `$or` ([condition1, condition2]), `$and`, `$not`, `$exists`. Example: `db.products.find({price: {$gt: 100}})` — products with price > 100.

---

**Q41.** What is the purpose of CSS media queries?

- A) Query server-side data using CSS
- B) Apply different styles based on device characteristics (screen width, orientation, print)
- C) Fetch external media files
- D) Query DOM elements for specific styles

**Answer: B**
**Explanation:** Media queries: Apply CSS rules conditionally based on device properties. `@media (max-width: 768px) { ... }` — styles for screens ≤768px (tablets, phones). Used for responsive web design — single codebase adapts to different screen sizes. Common breakpoints: 576px (xs), 768px (sm), 992px (md), 1200px (lg). Mobile-first: Start with mobile styles, add larger breakpoints.

---

**Q42.** What does `fetch()` do in JavaScript?

- A) Fetch elements from the DOM
- B) Make HTTP requests to a server and return a Promise
- C) Fetch data from localStorage
- D) Download and install npm packages

**Answer: B**
**Explanation:** `fetch(url, options)`: Modern Web API for making HTTP requests. Returns a Promise. `fetch('/api/users').then(res => res.json()).then(data => console.log(data))`. Or with async/await: `const res = await fetch(url); const data = await res.json()`. Replaces older XMLHttpRequest (XHR). Options: method, headers, body (for POST/PUT).

---

**Q43.** In JavaScript, what is JSON?

- A) JavaScript Oriented Notation
- B) JavaScript Object Notation — lightweight data interchange format
- C) A JavaScript database query language
- D) Java Serialized Object Network

**Answer: B**
**Explanation:** JSON (JavaScript Object Notation): Text-based data format for exchanging data. `{"name": "Alice", "age": 30, "hobbies": ["reading"]}`. Supported by all major languages. `JSON.stringify(obj)` — JS object → JSON string. `JSON.parse(str)` — JSON string → JS object. Used in: REST API responses, config files (package.json), localStorage. Keys MUST be strings in double quotes.

---

**Q44.** What is the CSS `z-index` property?

- A) Zoom index for responsive scaling
- B) Controls the stacking order of positioned elements (higher z-index appears on top)
- C) Zero-index for array-like CSS selectors
- D) Index position in CSS grid

**Answer: B**
**Explanation:** `z-index`: Controls the stacking order (third dimension) of overlapping positioned elements (position ≠ static). Higher z-index = appears on top. Default: auto (follows DOM order). Negative values possible. Only works on positioned elements (`position: relative/absolute/fixed/sticky`). Within a stacking context — parent z-index limits children.

---

**Q45.** What does `display: flex; justify-content: center` do?

- A) Centers the flex container vertically on the page
- B) Centers flex children along the main axis (horizontally in a row)
- C) Centers the container on the page
- D) Adds equal margins around each flex child

**Answer: B**
**Explanation:** `justify-content`: Aligns items along the main axis. Default `flex-direction: row` = horizontal main axis. Values: `flex-start` (left), `flex-end` (right), `center` (middle), `space-between` (equal gaps between), `space-around` (equal gaps around), `space-evenly`. `align-items`: Cross-axis alignment (vertical for row direction): `center`, `flex-start`, `flex-end`, `stretch`.

---

**Q46.** What is a closure in JavaScript?

- A) The closing tag of an HTML element
- B) A function that retains access to variables from its outer scope even after the outer function returns
- C) A method for closing popup windows
- D) The process of ending a JavaScript session

**Answer: B**
**Explanation:** Closure: Function "closes over" variables from its enclosing scope. Example: `function counter() { let count = 0; return function() { return ++count; }; }` — the returned function retains access to `count`. Each call to `counter()` creates a separate closure (independent `count`). Used for: data privacy, factory functions, partial application, module pattern.

---

**Q47.** In MySQL, what does `FOREIGN KEY` constraint enforce?

- A) Encryption of the referenced column
- B) Referential integrity — the foreign key value must exist as a primary key in the referenced table
- C) Uniqueness of the foreign key column
- D) Auto-indexing of the foreign key

**Answer: B**
**Explanation:** Foreign Key: Enforces referential integrity — ensures values in the foreign key column exist as primary key values in the referenced table. Prevents orphan records. `ON DELETE CASCADE` — deletes child records when parent is deleted. `ON UPDATE CASCADE` — updates foreign key when parent PK changes. `ON DELETE SET NULL` — sets FK to NULL.

---

**Q48.** Which MongoDB method finds all documents in a collection?

- A) `db.collection.getAll()`
- B) `db.collection.find({})`
- C) `db.collection.findAll()`
- D) `db.collection.select()`

**Answer: B**
**Explanation:** MongoDB CRUD: `db.collection.insertOne({})`, `db.collection.insertMany([])`, `db.collection.find({})` (all documents), `db.collection.findOne({query})`, `db.collection.updateOne({filter}, {$set: {field: value}})`, `db.collection.deleteOne({filter})`, `db.collection.deleteMany({})`. `find()` returns a cursor; `find({}).toArray()` materializes it.

---

**Q49.** What is a RESTful API?

- A) A type of database API
- B) An API following REST architectural principles: stateless, client-server, uses HTTP methods for CRUD operations
- C) An API that requires a REST period before each call
- D) A real-time streaming API

**Answer: B**
**Explanation:** REST (Representational State Transfer): Architectural style for APIs. Principles: Stateless (each request contains all info needed), Client-server separation, Cacheable, Uniform interface (consistent resource URLs + HTTP methods). CRUD via HTTP: Create→POST, Read→GET, Update→PUT/PATCH, Delete→DELETE. Resource URLs: `/api/v1/users`, `/api/v1/users/123`.

---

**Q50.** In JavaScript, what does `typeof null` return?

- A) "null"
- B) "undefined"
- C) "object"
- D) "boolean"

**Answer: C**
**Explanation:** `typeof null === "object"` — this is a longstanding JavaScript bug (too late to fix without breaking web). Workarounds: `if (x === null)` to specifically check for null. `typeof` returns: "number", "string", "boolean", "undefined", "object" (objects AND null), "function", "symbol", "bigint". `typeof undefined === "undefined"`, `typeof {} === "object"`.

---

**Q51.** What does `Array.prototype.filter()` return?

- A) The first matching element
- B) A new array containing only elements for which the callback returns true
- C) The index of matching elements
- D) True/false indicating if any element matches

**Answer: B**
**Explanation:** `filter(callback)`: Returns NEW array with elements where callback returned truthy. Original array unchanged. `[1,2,3,4,5].filter(x => x > 3)` → `[4,5]`. `find()` returns first matching element (not array). `findIndex()` returns index. `some()` → boolean (any match). `every()` → boolean (all match). These functional methods are preferred over explicit for-loops.

---

**Q52.** What is a CSS preprocessor like SASS/SCSS?

- A) A compiler that converts CSS to HTML
- B) Extends CSS with variables, nesting, mixins, functions — compiled to standard CSS
- C) A CDN for CSS files
- D) A minification tool for CSS

**Answer: B**
**Explanation:** CSS preprocessors (SASS/SCSS, Less, Stylus): Extend CSS syntax with: Variables (`$primary-color: #333`), Nesting (mirror HTML structure), Mixins (reusable style blocks), Partials + Import, Math operations, Functions. Compiled to standard CSS before deployment. SCSS is the CSS-like syntax of SASS (uses `{}` instead of indentation).

---

**Q53.** What is SQL injection prevention best practice?

- A) Escaping all HTML characters
- B) Using parameterized queries (prepared statements) to separate SQL code from user input
- C) Encrypting database passwords
- D) Using HTTPS

**Answer: B**
**Explanation:** SQL injection prevention: **Parameterized queries/prepared statements** — SQL code and data are sent separately; database NEVER interprets user input as code. Example: `SELECT * FROM users WHERE id = ?` with `?` bound to user input. Never concatenate user input into SQL strings. Also: Input validation, stored procedures, least-privilege DB users, WAF.

---

**Q54.** What is the `<meta charset="UTF-8">` tag in HTML?

- A) Defines the page meta keywords for SEO
- B) Specifies the character encoding for the HTML document
- C) Meta information for CSS styles
- D) Defines the author of the document

**Answer: B**
**Explanation:** `<meta charset="UTF-8">`: Tells the browser the character encoding used in the document. UTF-8 can represent all Unicode characters (supports all languages, symbols, emoji). Must be in `<head>`, before `<title>`. Without it, browsers may misinterpret characters, showing garbage characters (mojibake). Other meta tags: viewport, description, keywords, robots.

---

**Q55.** In JavaScript, what is the spread operator `...`?

- A) Marks remaining parameters in a function
- B) Expands iterable (array, string, object) into individual elements
- C) A comment syntax
- D) Null coalescing operator

**Answer: B**
**Explanation:** Spread operator `...`: Expands iterables. Array spread: `const merged = [...arr1, ...arr2]` — merges arrays. Object spread: `const updated = {...obj, newProp: value}` — copies + adds properties. Function call: `Math.max(...numbers)` — spreads array as arguments. Rest parameters (opposite): `function(...args)` collects individual args into array.

---

**Q56.** What does `SELECT DISTINCT` do in SQL?

- A) Select only unique/distinct column names
- B) Return unique values only — removes duplicate rows from the result set
- C) Select the first distinct value
- D) Select rows with distinct (different) data types

**Answer: B**
**Explanation:** `SELECT DISTINCT column FROM table`: Returns unique values, removing duplicate rows. Example: `SELECT DISTINCT country FROM customers` — lists each country once even if multiple customers share it. Distinct applies to the combination of all selected columns. Slightly more expensive than SELECT (requires deduplication).

---

**Q57.** What is CORS (Cross-Origin Resource Sharing)?

- A) A type of cross-site attack
- B) Browser security mechanism that controls how web pages can request resources from a different origin
- C) A CSS property for cross-browser compatibility
- D) A JavaScript API for database access

**Answer: B**
**Explanation:** CORS: Browser security feature — by default, JavaScript can only make AJAX requests to the same origin (protocol + domain + port). Cross-origin requests blocked unless the server responds with appropriate `Access-Control-Allow-Origin` headers. Server must explicitly allow cross-origin requests. Prevents malicious scripts from reading data from other sites. Preflight OPTIONS request for non-simple requests.

---

**Q58.** In HTML forms, what does the `action` attribute specify?

- A) The HTTP method to use
- B) The URL where form data is sent when submitted
- C) The action to perform on validation failure
- D) JavaScript function to call on submit

**Answer: B**
**Explanation:** HTML `<form>` attributes: `action="url"` — where to send form data (URL/path). `method="GET"` (data appended to URL query string) or `method="POST"` (data in request body, more secure for sensitive data). `enctype="multipart/form-data"` — for file uploads. Without `action`, form submits to the current page.

---

**Q59.** What does CSS `float` property do?

- A) Makes element float on top of other elements
- B) Takes element out of normal flow and places it left/right, allowing text to wrap around it
- C) Creates floating animations
- D) Aligns elements in flexbox

**Answer: B**
**Explanation:** `float: left/right`: Element is taken out of normal flow and pushed to left/right. Surrounding inline content wraps around it. Originally for text wrapping around images. `clear: both` — element moves below floated elements. Float-based layouts are largely replaced by Flexbox/Grid. `overflow: hidden` or clearfix hack clears float containers.

---

**Q60.** What is the purpose of `<script defer>` attribute in HTML?

- A) Delays script execution by 5 seconds
- B) Script is downloaded in parallel but executed after HTML parsing is complete (in order)
- C) Makes script load asynchronously without waiting for HTML
- D) Defers script to load only when user scrolls to it

**Answer: B**
**Explanation:** Script loading: Default: HTML parsing stops while script downloads + executes (blocks). `async`: Downloads in parallel, executes immediately when downloaded (may execute out of order, before DOM is ready). `defer`: Downloads in parallel, executes AFTER HTML parsing completes, in document order. Use `defer` for scripts that need the full DOM. Place scripts in `<head>` with `defer` = best practice.

---
*End of MCQ Set — Web Development | 60 Questions*
