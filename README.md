# Instructions

## Running Your Project with Live Server

### Step 1: Install Live Server

1. Open **Visual Studio Code**.
2. Click the **Extensions** icon on the left sidebar.
3. Search for **Live Server**.
4. Install the extension named **Live Server** by **Ritwick Dey**.

### Step 2: Open your project

1. Select **File → Open Folder...**
2. Open your project folder.

### Step 3: Start Live Server

Open `register.html`.

You can start Live Server using either of the following methods:

- Right-click `register.html` and select **Open with Live Server**.
- Click the **Go Live** button in the bottom-right corner of Visual Studio Code.

Your browser should automatically open the website using an address similar to one of the following:

```text
http://127.0.0.1:5500/register.html
```

or

```text
http://localhost:5500/register.html
```

Notice that the URL begins with **`http://`** instead of **`file://`**.

## Adding JavaScript Functionality

### Internal (Embedded) JavaScript

#### Register.html

##### Step 1: Create the `<script>` element

Add this `<script>` element just before the closing `</body>` tag in `register.html`.

```html
<body>

    <script>

    </script>
</body>
```

---

##### Step 2: Find the form using the DOM

Inside the `<script>` element, find the form using the browser's DOM through the `document` object and assign it to a variable named `registerForm` as shown below:

```html
<script>
    const registerForm = document.querySelector("form");
</script>
```

Alternatively, if your form has a `name` attribute with the value `registerForm`, you can use `document.forms`, which is also part of the DOM as shown below:

```html
<form name="registerForm"></form>
```

```html
<script>
    const registerForm = document.forms["registerForm"];
</script>
```

---

##### Step 3: Add a submit event listener

Below the line where you declared the `registerForm` variable, add a `submit` event listener to the form.

```html
<script>
    registerForm.addEventListener("submit", function (event) {

    });
</script>
```

The code inside the `<script>` element should now look like this:

```html
<script>
    const registerForm = document.querySelector("form");

    registerForm.addEventListener("submit", function (event) {

    });
</script>
```

---

##### Step 4: Test the form

Display an alert inside the submit event listener to confirm that the event is being triggered as shown below:

```html
<script>
    const registerForm = document.querySelector("form");

    registerForm.addEventListener("submit", function (event) {
        event.preventDefault();

        alert("Register button clicked!");
    });
</script>
```

> **Note:** `event.preventDefault();` stops the browser from automatically submitting the form. This allows the JavaScript code to process the form data before the page reloads or redirects.

Save the file, open it in your browser, and click the **Register** button. You should see a pop-up message.

---

##### Step 5: Read the values from the input fields

Inside the submit event listener, create variables for each input field, read their values, and display them in the browser console.

```html
<script>
    const registerForm = document.querySelector("form");

    registerForm.addEventListener("submit", function (event) {
        event.preventDefault();

        const fullName = document.getElementById("fullname").value;
        const email = document.getElementById("email").value;
        const username = document.getElementById("username").value;
        const password = document.getElementById("password").value;

        console.log("Full Name:", fullName);
        console.log("Email:", email);
        console.log("Username:", username);
        console.log("Password:", password);
    });
</script>
```

Save the file and test the code by opening the browser's **Developer Tools** and selecting the **Console** tab.

---

##### Step 6: Save the user to Local Storage

For this tutorial, we will use **Local Storage** to store users. Later, we will replace Local Storage with a proper backend and database such as **Firebase Firestore**, **SQL Server**, **MySQL**, or **PostgreSQL**.

Store all registered users in an array so that the login page can access them. Each new user should be appended to the existing array.

Also add a `loggedIn` property, which will be updated after a successful login.

```html
<script>
    const registerForm = document.querySelector("form");

    registerForm.addEventListener("submit", function (event) {
        event.preventDefault();

        const fullName = document.getElementById("fullname").value;
        const email = document.getElementById("email").value;
        const username = document.getElementById("username").value;
        const password = document.getElementById("password").value;

        const user = {
            fullName: fullName,
            email: email,
            username: username,
            password: password,
            loggedIn: false
        };

        let users = JSON.parse(localStorage.getItem("users")) || [];

        users.push(user);

        localStorage.setItem("users", JSON.stringify(users));

        alert("Registration successful!");
    });
</script>
```

---

#### Login.html

##### Step 7: Apply the same steps to `login.html`.

Instead of creating a new user, retrieve the users from Local Storage, compare the entered username and password with the stored users, and if a match is found:

- Set the user's `loggedIn` property to `true`.
- Save the updated users array back to Local Storage.
- Redirect the user to `user.html`.

If no matching user is found, display an appropriate error message.

```html
<script>
    const loginForm = document.querySelector("form");

    loginForm.addEventListener("submit", function (event) {
        event.preventDefault();

        const username = document.getElementById("username").value;
        const password = document.getElementById("password").value;

        let users = JSON.parse(localStorage.getItem("users")) || [];
        let userFound = false;

        for (let i = 0; i < users.length; i++) {

            if (
                users[i].username === username &&
                users[i].password === password
            ) {
                users[i].loggedIn = true;

                localStorage.setItem("users", JSON.stringify(users));

                alert("Login successful!");

                window.location.href = "user.html";

                userFound = true;

                break;
            }
        }

        if (!userFound) {
            alert("Invalid username or password.");
        }
    });
</script>
```

### External JavaScript

#### Step 8: Create an external JavaScript file

Create a new files named `user.html` and `user.script.js`  with the codes below respectively, and then test!

##### user.html


```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>User Dashboard</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="page-container">
        <h1>MyCompany</h1>

        <h2>Current User</h2>
        <div id="currentUser"></div>

        <h2>Other Users</h2>
        <div id="otherUsers"></div>
    </div>

    <script src="user.script.js"></script>

</body>
</html>
```

##### user.script.js

```javascript
const users = JSON.parse(localStorage.getItem("users")) || [];

const currentUserContainer = document.getElementById("currentUser");
const otherUsersContainer = document.getElementById("otherUsers");

for (let i = 0; i < users.length; i++) {

    const user = users[i];

    const userDetails = document.createElement("p");

    userDetails.textContent =
        "Full Name: " + user.fullName +
        " | Email: " + user.email +
        " | Username: " + user.username;

    if (user.loggedIn) {
        currentUserContainer.appendChild(userDetails);
    } else {
        otherUsersContainer.appendChild(userDetails);
    }
}
```

# Explanation

## Live Server

A web application must be served by a web server in order to behave like a real website. During development, we use a local web server such as **Live Server**. In production, the application is hosted on a web server and is accessible over a private network or the public internet, depending on how it is deployed.

When you run your application with Live Server, it is served over HTTP (for example, `http://localhost:5500`) instead of the `file://` protocol. This avoids browser security restrictions and allows other devices on the same network to access your application if network access is enabled.

---

## Embedded JavaScript

Embedded (or internal) JavaScript is written directly inside an HTML file using the `<script>` element. The code only applies to that particular HTML page.

```html
<script>

</script>
```

---

## External JavaScript

External JavaScript is written in a separate file with the `.js` extension. It is then linked to one or more HTML pages using the `src` attribute of the `<script>` element.

Using external JavaScript makes your code easier to read, maintain, and reuse because multiple HTML pages can use the same JavaScript file.

```html
<script src="user.script.js"></script>
```

---

## Variables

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

## Arrays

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

## Objects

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

## The DOM (Document Object Model)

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

## Event Listeners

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

## Conditions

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

## Loops

Loops allow you to repeat a block of code.

A `for` loop is commonly used to iterate through an array.

```javascript
for (let i = 0; i < users.length; i++) {
    console.log(users[i]);
}
```

---

## Further Learning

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

