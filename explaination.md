# Live Server

A web application must be served by a web server in order to behave like a real website. During development, we use a local web server such as **Live Server**. In production, the application is hosted on a web server and is accessible over a private network or the public internet, depending on how it is deployed.

When you run your application with Live Server, it is served over HTTP (for example, `http://localhost:5500`) instead of the `file://` protocol. This avoids browser security restrictions and allows other devices on the same network to access your application if network access is enabled.

---

# Embedded JavaScript

Embedded (or internal) JavaScript is written directly inside an HTML file using the `<script>` element. The code only applies to that particular HTML page.

```html
<script>

</script>
```

---

# External JavaScript

External JavaScript is written in a separate file with the `.js` extension. It is then linked to one or more HTML pages using the `src` attribute of the `<script>` element.

Using external JavaScript makes your code easier to read, maintain, and reuse because multiple HTML pages can use the same JavaScript file.

```html
<script src="user.script.js"></script>
```

---

# Variables

Variables are used to store values in memory. JavaScript provides three ways to declare variables:

- `const`
- `let`
- `var`

Each has a different purpose.

```javascript
const companyName = "MyCompany";
let username = "john";
var age = 25;
```

A variable can be declared without a value and assigned one later.

```javascript
let username;

username = "john";
```

Assigning a value to a variable for the first time is called **initialisation**.

---

# Arrays

An array is a collection used to store multiple values.

```javascript
const users = [
    "John",
    "Mary",
    "Peter"
];
```

Array elements are accessed using their index.

The first element is at index `0`.

```javascript
console.log(users[0]); // John
console.log(users[1]); // Mary
console.log(users[2]); // Peter
```

---

# Objects

An object groups related information together using properties.

```javascript
const user = {
    fullName: "John Smith",
    email: "john@gmail.com",
    username: "john123",
    loggedIn: false
};
```

Objects are commonly stored inside arrays.

```javascript
const users = [
    {
        fullName: "John Smith",
        username: "john123"
    },
    {
        fullName: "Mary Jones",
        username: "mary123"
    }
];
```

---

# The DOM (Document Object Model)

Browsers provide the **Document Object Model (DOM)**, which exposes objects and functions that JavaScript can use to interact with an HTML page.

One of the most commonly used DOM objects is the `document` object.

Although browsers do not literally implement it like the example below, you can think of it conceptually as something similar:

```text
Browser
└── document
    ├── getElementById()
    ├── querySelector()
    ├── createElement()
    ├── forms
    └── ...
```

This allows JavaScript to interact with HTML elements.

```javascript
document.getElementById("username");
document.querySelector("form");
```

---

# Event Listeners

An event listener waits for an event, such as a button click or form submission, before running JavaScript code.

```javascript
registerForm.addEventListener("submit", function (event) {

});
```

Some common events include:

- `click`
- `submit`
- `change`
- `input`
- `keydown`

---

# Conditions

Conditions allow your program to make decisions.

The most common conditional statement is the `if` statement.

```javascript
if (username === "john") {
    alert("Welcome!");
}
```

You can also use `else` to perform an alternative action.

```javascript
if (username === "john") {
    alert("Welcome!");
} else {
    alert("Invalid username.");
}
```

---

# Loops

Loops allow you to repeat a block of code.

A `for` loop is commonly used to iterate through an array.

```javascript
for (let i = 0; i < users.length; i++) {
    console.log(users[i]);
}
```

---

# Further Learning

This tutorial introduces only the JavaScript concepts needed to build a simple login and registration system.

A separate JavaScript course will cover the language in greater detail, including:

- Variables
- Data types
- Operators
- Functions
- Objects
- Arrays
- Loops
- Conditions
- Classes
- Modules
- Asynchronous programming
- The DOM
- Events
- Error handling
- And many other JavaScript features.