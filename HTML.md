### HTML – Complete Basic to Advanced Notes

These notes are divided into three levels: beginner, intermediate and advanced, with practical examples and interview questions.

| Level        | Topics                                                            |
| ------------ | ----------------------------------------------------------------- |
| Beginner     | Tags, elements, attributes, headings, links, images, lists        |
| Intermediate | Tables, forms, semantic HTML, multimedia, CSS integration         |
| Advanced     | DOM, accessibility, SEO, responsive design, Web APIs, performance |

### Level 1: HTML Basics

### 1\. What is HTML?

HTML stands for HyperText Markup Language.

* Used to create the structure of a website.

* It is a markup language, not a programming language.

* It uses tags to represent webpage content.

* Browsers interpret HTML and display web pages.

* HTML files have the `.html` extension.

| Technology | Responsibility          |
| ---------- | ----------------------- |
| HTML       | Website structure       |
| CSS        | Design and styling      |
| JavaScript | Logic and functionality |

### 2\. Basic HTML structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>My Website</title>
</head>
<body>
    <h1>Hello World</h1>
    <p>Welcome to my website.</p>
</body>
</html>
```

| Tag             | Explanation             |
| --------------- | ----------------------- |
| <!DOCTYPE html> | Declares modern HTML    |
| <html>          | Root element            |
| <head>          | Contains metadata       |
| <title>         | Browser tab name        |
| <body>          | Visible webpage content |
| <h1>            | Main heading            |
| <p>             | Paragraph               |

Browser output

### Hello World

Welcome to my website.

### 3\. Tags, elements and attributes

Tag: Defines the type of element.

Element: Includes the tag and its content.

Attribute: Provides additional information about an element.

```html
<p class="message">Hello World</p>
```

### 4\. Types of HTML elements

Normal elements: Have opening and closing tags.

```html
<p>Paragraph</p>
<h1>Heading</h1>
<div>Container</div>
```

Void elements: Do not have closing tags or child content.

```html
<br>
<hr>
<img src="photo.jpg" alt="Photo">
<input type="text">
```

### 5\. HTML headings

```html
<h1>Heading 1</h1>
<h2>Heading 2</h2>
<h3>Heading 3</h3>
<h4>Heading 4</h4>
<h5>Heading 5</h5>
<h6>Heading 6</h6>
```

Browser output

`h1` represents the highest heading level and `h6` represents the lowest.

### 6\. Text formatting tags

| Tag      | Purpose                           |
| -------- | --------------------------------- |
| <b>      | Bold appearance                   |
| <strong> | Important text                    |
| <i>      | Alternate voice, typically italic |
| <em>     | Emphasized text                   |
| <u>      | Underlined annotation             |
| <mark>   | Highlighted text                  |
| <small>  | Small print                       |
| <del>    | Deleted text                      |
| <ins>    | Inserted text                     |
| <sub>    | Subscript                         |
| <sup>    | Superscript                       |
| <br>     | Line break                        |
| <hr>     | Thematic break                    |
| <pre>    | Preformatted text                 |

```html
<strong>Important</strong>
<em>Welcome</em>
<p>H<sub>2</sub>O</p>
<p>10<sup>2</sup></p>
```

Browser output

Important

Welcome

H₂O

10²

### 7\. HTML attributes

| Attribute | Purpose                       |
| --------- | ----------------------------- |
| id        | Unique element identification |
| class     | Groups elements               |
| style     | Inline CSS                    |
| src       | Resource path                 |
| href      | Link destination              |
| alt       | Alternative image text        |
| title     | Additional information        |
| width     | Width                         |
| height    | Height                        |
| hidden    | Hides element                 |

```html
<p id="intro" class="text">
    Welcome
</p>
```

Difference between ID and Class: An ID must be unique within a document, while a class can be used for multiple elements.

### 8\. HTML links

The anchor tag is used to create hyperlinks.

```html
<a href="https://google.com">
    Open Google
</a>
```

Open in a new tab:

```html
<a href="https://google.com" target="_blank"
   rel="noopener">
    Open Google
</a>
```

Other types of links:

```html
<a href="about.html">About Us</a>

<a href="#contact">Contact Section</a>

<a href="mailto:abc@example.com">Email</a>

<a href="tel:1234567890">Call</a>
```

### 9\. HTML images

```html
<img src="photo.jpg"
     alt="Profile photo"
     width="200"
     height="200">
```

`src` specifies the image location. `alt` provides alternative text for accessibility and when the image cannot load.

### 10\. HTML lists

Ordered list

```html
<ol>
  <li>HTML</li>
  <li>CSS</li>
  <li>JavaScript</li>
</ol>
```

* HTML

* CSS

* JavaScript

Unordered list

```html
<ul>
  <li>HTML</li>
  <li>CSS</li>
  <li>JavaScript</li>
</ul>
```

* HTML

* CSS

* JavaScript

Description list:

```html
<dl>
    <dt>HTML</dt>
    <dd>Markup language</dd>

    <dt>CSS</dt>
    <dd>Styling language</dd>
</dl>
```

### 11\. HTML comments

Comments are not displayed on the webpage.

```html
<!-- This is a comment -->
```

Comments are useful for explaining code, but never store passwords or secrets inside them because users can inspect the source code.

### 12\. Block-level and inline elements

| Block-level                     | Inline                       |
| ------------------------------- | ---------------------------- |
| Starts on a new line by default | Continues on the same line   |
| Usually takes available width   | Takes required content width |
| div, p, h1, section             | span, a, strong, em          |

Block-level elements

Block 1

Block 2

Block 3

Inline elements

Inline 1

Inline 2

Inline 3

CSS can change the default display behaviour.

### 13\. Difference between DIV and SPAN

`div` is a generic block container.

```html
<div>
    <h2>Employee Details</h2>
    <p>Employee Name: Rahul</p>
</div>
```

`span` is a generic inline container.

```html
<p>My name is <span>Rahul</span></p>
```

### Level 2: Intermediate HTML

### 14\. HTML tables

Tables are used to represent data in rows and columns.

```html
<table border="1">
    <tr>
        <th>Name</th>
        <th>Department</th>
        <th>Salary</th>
    </tr>
    <tr>
        <td>Rahul</td>
        <td>Developer</td>
        <td>50000</td>
    </tr>
    <tr>
        <td>Amit</td>
        <td>DevOps</td>
        <td>60000</td>
    </tr>
</table>
```

Output:

| Name  | Department | Salary |
| ----- | ---------- | ------ |
| Rahul | Developer  | 50000  |
| Amit  | DevOps     | 60000  |

| Tag       | Purpose            |
| --------- | ------------------ |
| <table>   | Creates table      |
| <tr>      | Table row          |
| <th>      | Table heading cell |
| <td>      | Table data cell    |
| <thead>   | Header section     |
| <tbody>   | Body section       |
| <tfoot>   | Footer section     |
| <caption> | Table title        |

Use CSS instead of the legacy `border` attribute in modern websites.

### Colspan and Rowspan

* `colspan` combines multiple columns.

* `rowspan` combines multiple rows.

```html
<td colspan="2">Employee Details</td>

<td rowspan="2">IT Department</td>
```

### 15\. HTML forms

Forms are used to collect information from users, such as login details, registration details and feedback.

```html
<form action="/register" method="POST">

    <label for="name">Name:</label>
    <input type="text" id="name" name="name">

    <label for="email">Email:</label>
    <input type="email" id="email" name="email">

    <label for="password">Password:</label>
    <input type="password" id="password"
           name="password">

    <button type="submit">Register</button>

</form>
```

Interactive form example

### Registration Form

Name

Email

Password (use sample text)

Register

### 16\. HTML input types

| Input type | Purpose                         |
| ---------- | ------------------------------- |
| text       | Normal text                     |
| password   | Masked password                 |
| email      | Email address                   |
| number     | Numeric value                   |
| radio      | Single selection within a group |
| checkbox   | Independent selections          |
| date       | Date selection                  |
| time       | Time selection                  |
| file       | File selection                  |
| range      | Slider                          |
| color      | Colour picker                   |
| tel        | Telephone number                |
| url        | Website URL                     |
| hidden     | Hidden input                    |
| submit     | Submit form                     |
| reset      | Reset form                      |

### Radio button

```html
<input type="radio" name="gender" value="male">
Male

<input type="radio" name="gender" value="female">
Female
```

### Checkbox

```html
<input type="checkbox" name="skill" value="html">
HTML

<input type="checkbox" name="skill" value="css">
CSS
```

### Dropdown

```html
<select name="city">
    <option>Pune</option>
    <option>Mumbai</option>
    <option>Bangalore</option>
</select>
```

### Textarea

```html
<textarea name="address" rows="4" cols="30">
</textarea>
```

Interactive browser-style outputGender

Male

Female

Skills

HTML

CSS

CityPuneAddress

### 17\. Form validation

HTML provides built-in validation without requiring JavaScript for basic checks.

```html
<input type="text" required>

<input type="text" minlength="3" maxlength="20">

<input type="number" min="18" max="60">

<input type="email" required>

<input type="text" pattern="[A-Za-z]+">
```

| Attribute    | Purpose                       |
| ------------ | ----------------------------- |
| required     | Mandatory field               |
| minlength    | Minimum characters            |
| maxlength    | Maximum characters            |
| min          | Minimum value                 |
| max          | Maximum value                 |
| pattern      | Regular expression validation |
| readonly     | Prevents editing              |
| disabled     | Disables input                |
| placeholder  | Displays hint                 |
| autofocus    | Automatically focuses field   |
| autocomplete | Controls autofill             |

Server-side validation is still mandatory because client-side validation can be bypassed.

### 18\. GET vs POST method

| GET                          | POST                                    |
| ---------------------------- | --------------------------------------- |
| Form data in URL query       | Form data in request body               |
| Can be bookmarked            | Submitted data is not bookmarked in URL |
| Suitable for retrieving data | Suitable for submitting data            |
| Example: Search              | Example: Registration                   |

```html
<form action="/search" method="GET">
```

```html
<form action="/login" method="POST">
```

POST does not automatically encrypt data. HTTPS is required for encryption in transit.

### 19\. Semantic HTML

Semantic tags describe the meaning and purpose of webpage content.

| Semantic tag | Purpose                     |
| ------------ | --------------------------- |
| <header>     | Header content              |
| <nav>        | Navigation links            |
| <main>       | Main page content           |
| <section>    | Related content section     |
| <article>    | Independent content         |
| <aside>      | Additional related content  |
| <footer>     | Footer content              |
| <figure>     | Self-contained illustration |
| <figcaption> | Figure description          |
| <time>       | Date or time                |
| <address>    | Contact information         |

Semantic HTML improves code readability, accessibility and search engine understanding. MDN +1

### 20\. HTML multimedia

### Audio

```html
<audio controls>
    <source src="song.mp3" type="audio/mpeg">
</audio>
```

### Video

```html
<video width="400" controls>
    <source src="video.mp4" type="video/mp4">
</video>
```

| Attribute | Purpose                                       |
| --------- | --------------------------------------------- |
| controls  | Playback controls                             |
| autoplay  | Automatic playback, subject to browser policy |
| muted     | Mutes sound                                   |
| loop      | Repeats media                                 |
| poster    | Video preview image                           |
| preload   | Media loading hint                            |

### 21\. HTML iframe

An iframe embeds another webpage inside the current webpage.

```html
<iframe
    src="about.html"
    title="About Us"
    width="500"
    height="300">
</iframe>
```

Used for embedded videos, maps and external web content. Some websites block iframe embedding for security reasons.

### 22\. HTML entities

Entities are used to represent special characters.

| Entity code | Output             |
| ----------- | ------------------ |
| &lt;        | <                  |
| &gt;        | >                  |
| &amp;       | &                  |
| &copy;      | ©                  |
| &reg;       | ®                  |
| &nbsp;      | Non-breaking space |
| &quot;      | "                  |
| &#8377;     | ₹                  |

### 23\. Connecting HTML with CSS

There are three ways to apply CSS.

### Inline CSS

```html
<p style="color: red;">Hello</p>
```

### Internal CSS

```html
<head>
    <style>
        p {
            color: red;
        }
    </style>
</head>
```

### External CSS

```html
<head>
    <link rel="stylesheet" href="style.css">
</head>
```

External CSS is generally preferred for larger projects because it is reusable and easier to maintain.

### 24\. Connecting HTML with JavaScript

### Internal JavaScript

```html
<script>
    console.log("Hello World");
</script>
```

### External JavaScript

```html
<script src="script.js" defer></script>
```

### Event handling

```html
<button onclick="alert('Hello')">
    Click Me
</button>
```

Try the exampleClick Me

### Level 3: Advanced HTML

### 25\. HTML DOM

DOM stands for Document Object Model.

When a browser loads HTML, it creates a tree-like representation of the document. JavaScript uses the DOM to access, modify, add and delete HTML elements.

Example:

```html
<p id="message">Hello</p>

<script>
    document.getElementById("message")
            .textContent = "Welcome";
</script>
```

The browser displays `Welcome` instead of `Hello`.

### Important DOM methods

| Method                   | Purpose                       |
| ------------------------ | ----------------------------- |
| getElementById()         | Select by ID                  |
| getElementsByClassName() | Select by class               |
| getElementsByTagName()   | Select by tag                 |
| querySelector()          | Select first matching element |
| querySelectorAll()       | Select all matching elements  |
| createElement()          | Create element                |
| appendChild()            | Add child element             |
| remove()                 | Remove element                |
| addEventListener()       | Register event handler        |

### 26\. HTML events

Events occur when users or browsers perform an action.

| Event     | Trigger                |
| --------- | ---------------------- |
| click     | Mouse click            |
| dblclick  | Double click           |
| mouseover | Mouse enters element   |
| mouseout  | Mouse leaves element   |
| keydown   | Keyboard key pressed   |
| keyup     | Keyboard key released  |
| submit    | Form submission        |
| change    | Committed value change |
| input     | Input value updated    |
| load      | Resource loaded        |
| focus     | Element receives focus |
| blur      | Element loses focus    |

Recommended JavaScript approach:

```html
<button id="btn">Click Me</button>

<script>
    document.getElementById("btn")
        .addEventListener("click", function () {
            alert("Button clicked");
        });
</script>
```

### 27\. HTML meta tags and SEO

SEO stands for Search Engine Optimization.

Meta tags provide information about the webpage to browsers and search engines.

```html
<head>
    <meta charset="UTF-8">

    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">

    <meta name="description"
          content="Learn web development">

    <meta name="author" content="Developer">

    <meta name="robots" content="index, follow">

    <title>Web Development Tutorial</title>
</head>
```

| Meta tag    | Purpose                                      |
| ----------- | -------------------------------------------- |
| charset     | Character encoding                           |
| viewport    | Mobile viewport configuration                |
| description | Page description                             |
| author      | Author information                           |
| robots      | Search engine crawling/indexing instructions |

Good SEO also requires meaningful titles, logical headings, descriptive links and useful content.

### 28\. Responsive HTML

Responsive websites adjust according to screen size.

Important viewport configuration:

```html
<meta name="viewport"
      content="width=device-width, initial-scale=1.0">
```

Responsive image using CSS:

```html
<img src="photo.jpg"
     alt="Landscape"
     style="max-width:100%; height:auto;">
```

Responsive images using HTML:

```html
<picture>
    <source media="(max-width: 600px)"
            srcset="small.jpg">

    <img src="large.jpg" alt="Landscape">
</picture>
```

CSS media queries, Flexbox and Grid are used for responsive layouts.

### 29\. HTML Canvas vs SVG

| Canvas                                 | SVG                             |
| -------------------------------------- | ------------------------------- |
| Pixel-based graphics                   | Vector-based graphics           |
| Drawing usually uses JavaScript        | Uses XML-based elements         |
| Suitable for games                     | Suitable for logos and diagrams |
| Drawing is not individual DOM elements | Shapes are DOM elements         |
| Resolution dependent                   | Resolution independent          |

Canvas example:

```html
<canvas id="myCanvas" width="300" height="150">
</canvas>

<script>
    let canvas = document.getElementById("myCanvas");
    let ctx = canvas.getContext("2d");

    ctx.fillStyle = "blue";
    ctx.fillRect(20, 20, 100, 60);
</script>
```

SVG example:

```html
<svg width="200" height="100">
    <circle cx="50" cy="50" r="40" fill="red"/>
</svg>
```

Canvas output

SVG output

### 30\. Web storage

Web Storage is a browser API accessed using JavaScript.

| Local Storage                    | Session Storage                |
| -------------------------------- | ------------------------------ |
| Persists across browser sessions | Usually lasts until tab closes |
| Shared across same-origin tabs   | Scoped to origin and tab       |
| Stores string values             | Stores string values           |

Local storage:

```javascript
localStorage.setItem("username", "Rahul");

let name = localStorage.getItem("username");

localStorage.removeItem("username");
```

Session storage:

```javascript
sessionStorage.setItem("language", "English");

sessionStorage.getItem("language");
```

Avoid storing passwords or sensitive authentication information in web storage.

### 31\. HTML accessibility

Accessibility makes websites usable by people with disabilities.

Important practices include using meaningful headings, descriptive image alternatives, associated form labels, keyboard-accessible controls and native semantic elements. MDN

```html
<label for="email">Email Address</label>
<input id="email" type="email">
```

ARIA example:

```html
<button aria-label="Close window">
    X
</button>
```

| Attribute        | Purpose                           |
| ---------------- | --------------------------------- |
| aria-label       | Accessible element name           |
| aria-hidden      | Hides from accessibility tree     |
| aria-expanded    | Expanded or collapsed state       |
| aria-describedby | Additional description            |
| role             | Defines accessibility role        |
| tabindex         | Controls keyboard focus behaviour |

Prefer native HTML elements whenever possible.

### 32\. Async vs Defer

These attributes control external JavaScript loading and execution.

HTML parsing

Script download

Script execution

Illustrative execution timelines

| Normal                              | Async                 | Defer                           |
| ----------------------------------- | --------------------- | ------------------------------- |
| Blocks HTML parsing                 | Downloads in parallel | Downloads in parallel           |
| Executes immediately after download | Executes when ready   | Executes after HTML parsing     |
| Parsing resumes after execution     | May interrupt parsing | Preserves deferred script order |

```html
<script src="app.js"></script>

<script src="analytics.js" async></script>

<script src="app.js" defer></script>
```

### 33\. HTML performance optimization

| Technique         | Benefit                             |
| ----------------- | ----------------------------------- |
| Lazy loading      | Delays off-screen resource loading  |
| Defer JavaScript  | Reduces parsing blockage            |
| Responsive images | Reduces unnecessary downloads       |
| Image dimensions  | Reduces layout shifts               |
| Preload           | Prioritizes critical resources      |
| Minification      | Reduces file size                   |
| External CSS      | Supports resource reuse and caching |

Lazy loading:

```html
<img src="photo.jpg"
     alt="Landscape"
     loading="lazy"
     width="600"
     height="400">
```

Preload:

```html
<link rel="preload" href="style.css" as="style">
```

### 34\. Advanced HTML elements

| Element    | Purpose                           |
| ---------- | --------------------------------- |
| <details>  | Expandable content                |
| <summary>  | Expandable content heading        |
| <dialog>   | Dialog or modal window            |
| <progress> | Task progress                     |
| <meter>    | Measurement within a range        |
| <datalist> | Input suggestions                 |
| <template> | Reusable inactive markup          |
| <slot>     | Web component content placeholder |
| <output>   | Calculation result                |

Example:

```html
<details>
    <summary>What is HTML?</summary>
    <p>HTML is a markup language.</p>
</details>

<progress value="70" max="100"></progress>
```

What is HTML?

Task progress

70%

### 35\. How a browser renders HTML

User enters website URL

Browser initiates navigation

HTTP request

Server returns HTML and related resources

HTML parsing

Browser creates DOM tree

CSS parsing

Browser creates CSSOM

Render tree

Combines relevant DOM and CSS information

Layout

Calculates size and position

Paint and compositing

Produces visible webpage

JavaScript can modify the DOM and CSS, which may trigger further rendering updates.

### HTML important interview questions

| Question                                     | Short answer                                                         |
| -------------------------------------------- | -------------------------------------------------------------------- |
| What is HTML?                                | Markup language for webpage structure.                               |
| Is HTML a programming language?              | No, it is a markup language.                                         |
| What is HTML5?                               | A major evolution of HTML; modern HTML follows a living standard.    |
| What is DOCTYPE?                             | Tells the browser to use standards mode for modern HTML.             |
| What is semantic HTML?                       | Elements that describe content meaning.                              |
| Difference between div and span?             | Generic block vs inline container by default.                        |
| Difference between ID and class?             | Unique identifier vs reusable grouping.                              |
| What is DOM?                                 | Object representation of the document.                               |
| What is an iframe?                           | Embeds another document.                                             |
| Difference between GET and POST?             | Query parameters vs request body for standard form submission.       |
| What is an alt attribute?                    | Alternative text for an image.                                       |
| What is a void element?                      | Element without children or closing tag.                             |
| Difference between strong and b?             | Importance vs drawing attention without added importance.            |
| What is viewport?                            | Visible area used to display webpage content.                        |
| What is lazy loading?                        | Delaying resource loading until needed.                              |
| What is accessibility?                       | Making websites usable by everyone.                                  |
| Difference between SVG and Canvas?           | Vector-based vs pixel-based graphics.                                |
| What is form validation?                     | Checking user input against requirements.                            |
| Difference between async and defer?          | Execute when ready vs after parsing.                                 |
| What is a data attribute?                    | Custom information stored on an HTML element.                        |
| Difference between readonly and disabled?    | Readonly fields can be submitted; disabled fields are not submitted. |
| What is the difference between href and src? | Link destination vs embedded resource location.                      |
| What is nesting?                             | Placing elements inside other elements.                              |
| What is ARIA?                                | Attributes that communicate accessibility information.               |
| What is local storage?                       | Persistent client-side key-value storage.                            |

### 7-day HTML practical learning plan

### Learning tracker

0/7 completed

Day 1 – FundamentalsCreate a personal introduction webpage.

Day 2 – Links, images and listsCreate a resume webpage.

Day 3 – Tables and formsCreate an employee registration form.

Day 4 – Semantic HTMLCreate a complete website layout.

Day 5 – CSS and responsive designCreate a mobile-friendly portfolio.

Day 6 – JavaScript and DOMCreate a calculator and form validation.

Day 7 – Advanced conceptsPractice accessibility, SEO and optimization.

### Recommended learning sequence

HTML

CSS

JavaScript

DOM Manipulation

REST API Integration

React.js

Full Stack Development

These notes include some JavaScript, CSS and browser APIs at the advanced level because they are closely related to practical HTML development, although they are not part of the HTML language itself.

Reference for further study: [MDN HTML Learning Guide](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content?utm_source=chatgpt.com) and [HTML Elements Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements?utm_source=chatgpt.com).

