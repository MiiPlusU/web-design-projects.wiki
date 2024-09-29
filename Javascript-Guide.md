[Element creation](https://www.theodinproject.com/lessons/foundations-dom-manipulation-and-events#element-creation)
document.createElement(tagName, [options]) - creates a new element of tag type tagName. [options] in this case means you can add some optional parameters to the function. Don’t worry about these at this point.
`const div = document.createElement("div");`



`element.querySelector(selector)` - returns a reference to the first match of selector.

`element.querySelectorAll(selectors)` - returns a “NodeList” containing references to all of the matches of the selectors.

`document.createElement(tagName, [options])` - creates a new element of tag type tagName. [options] in this case means you can add some optional parameters to the function. Don’t worry about these at this point.


[Append elements](https://www.theodinproject.com/lessons/foundations-dom-manipulation-and-events#append-elements)
`parentNode.appendChild(childNode)` - appends childNode as the last child of parentNode.

`parentNode.insertBefore(newNode, referenceNode)` - inserts newNode into parentNode before referenceNode.

[Remove elements](https://www.theodinproject.com/lessons/foundations-dom-manipulation-and-events#remove-elements)
`parentNode.removeChild(child)` - removes child from parentNode on the DOM and returns a reference to child.


`[Adding inline style](https://www.theodinproject.com/lessons/foundations-dom-manipulation-and-events#adding-inline-style)`
// adds the indicated style rule to the element in the div variable
`div.style.color = "blue";`

// adds several style rules
`div.style.cssText = "color: blue; background: white;";`

// adds several style rules
`div.setAttribute("style", "color: blue; background: white;");`

// creates a new div referenced in the variable 'div'
`const div = document.createElement("div");`

// dot notation with kebab case: doesn't work as it attempts to subtract color from div.style.background
// equivalent to: div.style.background - color
`div.style.background-color;`

// dot notation with camelCase: works, accesses the div's background-color style
`div.style.backgroundColor;`

// bracket notation with kebab-case: also works
`div.style["background-color"];`

// bracket notation with camelCase: also works
`div.style["backgroundColor"];`

[Editing attributes](https://www.theodinproject.com/lessons/foundations-dom-manipulation-and-events#editing-attributes)
// if id exists, update it to 'theDiv', else create an id with value "theDiv"
`div.setAttribute("id", "theDiv");`

// returns value of specified attribute, in this case "theDiv"
`div.getAttribute("id");`

// removes specified attribute
`div.removeAttribute("id");`


[Working with classes](https://www.theodinproject.com/lessons/foundations-dom-manipulation-and-events#working-with-classes)
// adds class "new" to your new div
`div.classList.add("new");`

// removes "new" class from div
`div.classList.remove("new");`

// if div doesn't have class "active" then add it, or if it does, then remove it
`div.classList.toggle("active");`
**It is often standard (and cleaner) to toggle a CSS style rather than adding and removing inline CSS.**


[Adding text content](https://www.theodinproject.com/lessons/foundations-dom-manipulation-and-events#adding-text-content)
// creates a text node containing "Hello World!" and inserts it in div
`div.textContent = "Hello World!";`


[Adding HTML content](https://www.theodinproject.com/lessons/foundations-dom-manipulation-and-events#adding-html-content)
// renders the HTML inside div
`div.innerHTML = "<span>Hello World!</span>";`
**Note that using textContent is preferred over innerHTML for adding text, as innerHTML should be used sparingly to avoid potential security risks. To understand the dangers of using innerHTML, watch this [video about preventing the most common cross-site scripting attack](https://youtube.com/watch?v=ns1LX6mEvyM).**


**Your JavaScript, for the most part, is run whenever the JS file is run or when the script tag is encountered in the HTML. If you are including your JavaScript at the top of your file, many of these DOM manipulation methods will not work because the JS code is being run before the nodes are created in the DOM. The simplest way to fix this is to include your JavaScript at the bottom of your HTML file so that it gets run after the DOM nodes are parsed and created.**

**Alternatively, you can link the JavaScript file in the <head> of your HTML document. Use the <script> tag with the src attribute containing the path to the JS file, and include the defer keyword to load the file after the HTML is parsed, as such:**

`<head>`
  `<script src="js-file.js" defer></script>`
`</head>`


## Events
There are three primary ways to go about this:

You can specify function attributes directly on your HTML elements.
You can set properties in the form of on<eventType>, such as onclick or onmousedown, on the DOM nodes in your JavaScript.
You can attach event listeners to the DOM nodes in your JavaScript.

Method 1
`<button onclick="alert('Hello World')">Click Me</button>`
This solution is less than ideal because we’re cluttering our HTML with JavaScript. Also, we can only set one “onclick” property per DOM element, so we’re unable to run multiple separate functions in response to a click event using this method.

Method 2
<!-- the HTML file -->
`<button id="btn">Click Me</button>`
// the JavaScript file
`const btn = document.querySelector("#btn");`
`btn.onclick = () => alert("Hello World");`
This is a little better. We’ve moved the JS out of the HTML and into a JS file, but we still have the problem that a DOM element can only have one “onclick” property.

Method 3
<!-- the HTML file -->
`<button id="btn">Click Me Too</button>`
// the JavaScript file
`const btn = document.querySelector("#btn");`
`btn.addEventListener("click", () => {`
  `alert("Hello World");`
`});`
Now, we maintain separation of concerns, and we also allow multiple event listeners if the need arises. Method 3 is much more flexible and powerful, though it is a bit more complex to set up.

Note that all three of these methods can be used with named functions like so:
<!-- the HTML file -->
<!-- METHOD 1 -->
<button onclick="alertFunction()">CLICK ME BABY</button>
// the JavaScript file
// METHOD 1
`function alertFunction() {`
  `alert("YAY! YOU DID IT!");`
`}`
<!-- the HTML file -->
<!-- METHODS 2 & 3 -->
`<button id="btn">CLICK ME BABY</button>`
// the JavaScript file
// METHODS 2 & 3
`function alertFunction() {`
  `alert("YAY! YOU DID IT!");`
`}`
`const btn = document.querySelector("#btn");`

// METHOD 2
`btn.onclick = alertFunction;`

// METHOD 3
`btn.addEventListener("click", alertFunction);`

`btn.addEventListener("click", function (e) {``
  ``console.log(e);``
``});`
**When we pass in alertFunction or function (e) {...} as an argument to addEventListener, we call this a callback. A callback is simply a function that is passed into another function as an argume**
**The e parameter in that callback function contains an object that references the event itself. Within that object you have access to many useful properties and methods (functions that live inside an object) such as which mouse button or key was pressed, or information about the event’s target - the DOM node that was clicked.**

[Attaching listeners to groups of nodes](https://www.theodinproject.com/lessons/foundations-dom-manipulation-and-events#attaching-listeners-to-groups-of-nodes)
`<div id="container">`
  `<button id="1">Click Me</button>`
  `<button id="2">Click Me</button>`
  `<button id="3">Click Me</button>`
`</div>`
`// buttons is a node list. It looks and acts much like an array.`
`const buttons = document.querySelectorAll("button");`

`// we use the .forEach method to iterate through each button`
`buttons.forEach((button) => {`
  `// and for each one we add a 'click' listener`
  `button.addEventListener("click", () => {`
    `alert(button.id);`
  `});`
`});`


**To start with, you can get a list of all the stylesheets attached to a document using [Document.stylesheets](https://developer.mozilla.org/en-US/docs/Web/API/Document/styleSheets), which returns an array-like object with [CSSStyleSheet](https://developer.mozilla.org/en-US/docs/Web/API/CSSStyleSheet) objects.**

**Note: Notice how the JavaScript property versions of the CSS styles are written in [lower camel case](https://developer.mozilla.org/en-US/docs/Glossary/Camel_case) whereas the CSS versions are hyphenated ([kebab-case](https://developer.mozilla.org/en-US/docs/Glossary/Kebab_case)) (e.g. backgroundColor versus background-color). Make sure you don't get these mixed up, otherwise it won't work.**

**At this point, we haven't really done anything useful! There is no point using JavaScript to create static content — you might as well just write it into your HTML and not use JavaScript. It is more complex than HTML, and creating your content with JavaScript also has other issues attached to it (such as not being readable by search engines).**

**# is used to select element by id**
**. is used to select element by class**
**can also use bracket notation button[name="blah"]**


**In JavaScript, there are situations where we refer to a function without parentheses (i.e., myFunction instead of myFunction()), typically when we want to pass the function itself as a value, rather than immediately invoking (executing) it.**

A shorter way to register an event handler is to place all code in an [anonymous function](https://www.javascripttutorial.net/javascript-anonymous-functions/), like this:

`let btn = document.querySelector('#btn');`

`btn.addEventListener('click',function() {`
    `alert('It was clicked!');`
`});`
Code language: JavaScript (javascript)
Alternatively, you can use an [arrow function](https://www.javascripttutorial.net/javascript-arrow-function/):

`let btn = document.querySelector('#btn');`

`btn.addEventListener('click',() => {`
    `alert('It was clicked!');`
`});`
apparently anonymous functions can be different from arrow functions
named functions have a name



## Event flow
* Event bubbling
an event starts at the most specific element and then flows upward toward the least specific element (the document or even [window](https://www.javascripttutorial.net/javascript-bom/javascript-window/)).

![image](https://github.com/user-attachments/assets/a318d40b-beea-40e0-97de-3f442b811062)
**Note that modern web browsers bubble the event up to the window object.**

* Event capturing
In the event-capturing model, an event starts at the least specific element and flows downward toward the most specific element.
![image](https://github.com/user-attachments/assets/406aa062-d7eb-40fb-a9d2-ae3f95354295)

## DOM Level 2 Event flow
**DOM level 2 events specify that event flow has three phases:**
* First, event capturing occurs, which provides the opportunity to intercept the event.
* Then, the actual target receives the event.
* Finally, event bubbling occurs, which allows a final response to the event.
![image](https://github.com/user-attachments/assets/a334da9f-93a1-43f0-bf48-8758b1d8be15)
**Note that the event object is only accessible inside the event handler. Once all the event handlers have been executed, the event object is automatically destroyed.**
<html>
<body>
<!--StartFragment-->
Property / Method | Description
-- | --
bubbles | true if the event bubbles
cancelable | true if the default behavior of the event can be canceled
currentTarget | the current element on which the event is firing
defaultPrevented | return true if the preventDefault() has been called.
detail | more information about the event
eventPhase | 1 for capturing phase, 2 for target, 3 for bubbling
preventDefault() | cancel the default behavior for the event. This method is only effective if the cancelable property is true
stopPropagation() | cancel any further event capturing or bubbling. This method only can be used if the bubbles property is true.
target | the target element of the event
type | the type of event that was fired

<!--EndFragment-->
</body>
</html>

## preventDefault()
example:
`let link = document.querySelector('a');

link.addEventListener('click',function(event) {
    console.log('clicked');
    event.preventDefault();
});`
**Note that the preventDefault() method does not stop the event from bubbling up the DOM. An event can be canceled when its cancelable property is true.**

## stopPropagation()
ex:
`let btn = document.querySelector('#btn');

btn.addEventListener('click', function(event) {
    console.log('The button was clicked!');
    event.stopPropagation();
});

document.body.addEventListener('click',function(event) {
    console.log('The body was clicked!');
});
`
explanation:
Without the stopPropagation() method, you would see two messages on the Console window.
However, the click event never reaches the body because the stopPropagation() was called on the click event handler of the button.
Summary



**JavaScript Page Load Events**

[DOMContentLoaded](https://www.javascripttutorial.net/javascript-dom/javascript-domcontentloaded/) – the browser fully loaded HTML and completed building the DOM tree. However, it hasn’t loaded external resources like stylesheets and images. In this event, you can start selecting DOM nodes or initialize the interface.
[load](https://www.javascripttutorial.net/javascript-dom/javascript-onload/) – the browser fully loaded the HTML and external resources like images and stylesheets.
[beforeunload](https://www.javascripttutorial.net/javascript-dom/javascript-beforeunload-event/) – fires before the page and resources are unloaded. You can use this event to show a confirmation dialog to confirm if you want to leave the page. By doing this, you can prevent data loss in case the user is filling out a form and accidentally clicks a link that navigates to another page.
[unload](https://www.javascripttutorial.net/javascript-dom/javascript-unload/) – fires when the page has completely unloaded. You can use this event to send the analytic data or to clean up resources.
`document.addEventListener('DOMContentLoaded',() => {
    // handle DOMContentLoaded event
});

document.addEventListener('load',() => {
    // handle load event
});

document.addEventListener('beforeunload',() => {
    // handle beforeunload event
});

document.addEventListener('unload',() => {
    // handle unload event
});
`


## **Introduction to JavaScript mouse events**
**Mouse events fire when you use the mouse to interact with the elements on the page. DOM Level 3 events define nine mouse events.**

### mousedown, mouseup, and click events
When you click an element, there are no less than three mouse events fire in the following sequence:
1. The mousedown fires when you press the mouse button on the element.
2. The mouseup fires when you release the mouse button on the element.
3. The click fires when one mousedown and one mouseup detected on the element.

### dblclick event
In practice, you rarely use the dblclick event. The dblclick event fires when you double-click over an element.
It takes two click events to cause a dblclick event to fire. The dblclick event has four distinct events fired in the following order:
![image](https://github.com/user-attachments/assets/04f683c1-53f9-40e4-aad1-8e0584c58bad)

### mousemove
The mousemove event fires repeatedly whenever you move the mouse cursor around an element. This mousemove event fires many times per second as the mouse is moved around, even if it is just by one pixel. This may lead to a performance issue if the event handler function is complex.

To avoid the performance issue, it is a good practice to add mousemove event handler only when you need it and remove it as soon as it is no longer needed, like this:
`element.onmousemove = mouseMoveEventHandler;
// ...
//  later, no longer use
element.onmousemove = null;`

### mouseover / mouseout
The mouseover fires when the mouse cursor is outside of the element and then moves inside the boundaries of the element.
The mouseout fires when the mouse cursor is over an element and then moves another element.

### mouseenter / mouseleave
The mouseenter fires when the mouse cursor is outside of an element and then moves inside the boundaries of the element.
The mouseleave fires when the mouse cursor is over an element and then moves to the outside of the element’s boundaries.
Both mouseenter and mouseleave does not bubble and does not fire when the mouse cursor moves over descendant elements.

### Registering mouse event handlers
let btn = document.querySelector('#btn');

btn.addEventListener('click',(event) => {
    console.log('clicked');
});


### Modifier keys
When you click an element, you may press one or more modifier keys: Shift, Ctrl, Alt, and Meta.
**Note the Meta key is the Windows key on Windows keyboards and the Command key on the Apple keyboard.**

### Getting Screen Coordinates
The screenX and screenY properties of the event passed to the mouse event handler return the screen coordinates of the location of the mouse in relation to the entire screen.
![image](https://github.com/user-attachments/assets/a9a3b4b3-9168-40cc-a15c-0dff797c14a2)

On the other hand, the clientX and clientY properties provide the horizontal and vertical coordinates within the application’s client area at which the mouse event occurred:
![image](https://github.com/user-attachments/assets/b9497dfc-de9b-4c24-842f-11dac48abcfb)
`<!DOCTYPE html>
<html>
<head>
    <title>JS Mouse Location Demo</title>
    <style>
        #track {
            background-color: goldenrod;
            height: 200px;
            width: 400px;
        }
    </style>
</head>
<body>
    <p>Move your mouse to see its location.</p>
    <div id="track"></div>
    <p id="log"></p>

    <script>
        let track = document.querySelector('#track');
        track.addEventListener('mousemove', (e) => {
            let log = document.querySelector('#log');
            log.innerText = 
            Screen X/Y: (${e.screenX}, ${e.screenY})
            Client X/Y: (${e.clientX}, ${e.clientY})
        });
    </script>
</body>
</html>`



## Introduction to JavaScript keyboard events
When you interact with the keyboard, the keyboard [events](https://www.javascripttutorial.net/javascript-dom/javascript-events/) are fired. There are three main keyboard events:

* keydown – fires when you press a key on the keyboard and fires repeatedly while you’re holding down the key.
* keyup – fires when you release a key on the keyboard.
* keypress – fires when you press a character keyboard like a,b, or c, not the left arrow key, home, or end keyboard, … The keypress also fires repeatedly while you hold down the key on the keyboard.

When you press a character key once on the keyboard, three keyboard events are fired in the following order:

* keydown
* keypress
* keyup
Both keydown and keypress events are fired before any change is made to the text box, whereas the keyup event fires after the changes have been made to the text box. If you hold down a character key, the keydown and keypress are fired repeatedly until you release the key.

**When you press a non-character key, the keydown event is fired first followed by the keyup event. If you hold down the non-character key, the keydown is fired repeatedly until you release the key.**

`let msg = document.getDocumentById('#message');

msg.addEventListener("keydown", (event) => {
    // handle keydown
});

msg.addEventListener("keypress", (event) => {
    // handle keypress
});

msg.addEventListener("keyup", (event) => {
    // handle keyup
});`

### The keyboard event properties
The keyboard event has two important properties: key and code. The key property returns the character that has been pressed whereas the code property returns the physical key code.

For example, if you press the z character key, the event.key returns z and event.code returns KeyZ.
`<!DOCTYPE html>
<html>
<head>
    <title>JavaScript Keyboard Events: Key/Code</title>
</head>
<body>
    <input type="text" id="message">

    <script>
        let textBox = document.getElementById('message');
        textBox.addEventListener('keydown', (event) => {
            console.log(`key=${event.key},code=${event.code}`);

        });
    </script>
</body>
</html>`




## Introduction to JavaScript Event Delegation

**In JavaScript, if you have a large number of [event handlers](https://www.javascripttutorial.net/javascript-dom/handling-events-in-javascript/) on a page, these event handlers will directly impact the performance because of the following reasons:**

**First, each event handler is a [function](https://www.javascripttutorial.net/javascript-function/) which is also an [object](https://www.javascripttutorial.net/javascript-objects/) that takes up memory. The more objects in the memory, the slower the performance.**
**Second, it takes time to assign all the event handlers, which causes a delay in the interactivity of the page.**

`let menu = document.querySelector('#menu');

menu.addEventListener('click', (event) => {
    let target = event.target;

    switch(target.id) {
        case 'home':
            console.log('Home menu item was clicked');
            break;
        case 'dashboard':
            console.log('Dashboard menu item was clicked');
            break;
        case 'report':
            console.log('Report menu item was clicked');
            break;
    }
});`

How it works.

When you click any <a> element inside the <ul> element with the id menu, the click event bubbles to the parent element which is the <ul> element. So instead of handling the click event of the individual <a> element, you can capture the click event at the parent element.
In the click event listener, you can access the target property which references the element that dispatches the event. To get the id of the element that the event fires, you use the target.id property.
Once having the id of the element that fires the click event, you can have the code that handles the event correspondingly.
The way that we handle the too-many-event-handlers problem is called the event delegation.

**The event delegation refers to the technique of using event bubbling to handle events at a higher level in the DOM than the element on which the event originated**

### JavaScript event delegation benefits
When it is possible, you can have a single event handler on the document that will handle all the events of a particular type. By doing this, you gain the following benefits:

* Less memory usage, better performance.
* Less time is required to set up event handlers on the page.
* The document object is available immediately. As long as the element is rendered, it can start functioning correctly without delay. You don’t need to wait for the DOMContentLoaded or load events.



## JavaScript dispatchEvent
To generate an event programmatically, you follow these steps:

* First, create a new Event object using Event constructor.
* Then, trigger the event using element.dispatchEvent() method.
Basically you create an event constructor and trigger the event with dispatchEvent() method

### Event constructor
To create a new event, you use the Event constructor like this:

`let event = new Event(type, [,options]);`
The Event constructor accepts two parameters:

### type
is a string that specifies the event type such as 'click'.

### options
is an object with two optional properties:

* bubbles: is a boolean value that determines if the event bubbles or not. If it is true then the event is bubbled and vice versa.
* cancelable: is also a boolean value that specifies whether the event is cancelable when it is true.

**By default, the options object is:**
**{ bubbles: false, cancelable: false}*
`let clickEvent = new Event('click');`

### dispatchEvent method
to trigger event:
`element.dispatchEvent(event);`
`<button class="btn">Test</button>`

**If the event comes from the user actions, the event.isTrusted property is set to true. In case the event is generated by code, the event.isTrusted is false. Therefore, you can examine the value of event.isTrusted property to check the “authenticity” of the event.**

**The Event is the base type of UIEvent which is the base type of other specific event types such as MouseEvent, TouchEvent, FocusEvent, and KeyboardEvent.**

**It’s a good practice to use the specialized event constructor like MouseEvent instead of using the generic Event type because these constructors provide more information specific to the events.**

**For example, the MouseEvent event has many other properties such as clientX and clientY that specify the horizontal and vertical coordinates at which the event occurred relative to the viewport:**

basically user driven events are trusted, code driven events are not trusted, keyword event name constructors provide more details and are better than generic constructor names, ex below:
`let clickEvent = new MouseEvent("click", {
    bubbles: true,
    cancelable: true,
    clientX: 150,
    clientY: 150
});`
**Use event.isTrusted to examine whether the event is generated from code or user actions.**

## Introduction to JavaScript custom events
To create a custom event, you use the CustomEvent() constructor:
`let event = new CustomEvent(eventType, options);`

**The CustomEvent() has two parameters:**

**The eventType is a string that represents the name of the event.**
**The options is an object has the detail property that contains any custom information about the event.**

The following example shows how to create a new custom event called highlight:
`let event = new CustomEvent('highlight', {
    detail: {backgroundColor: 'yellow'}
});
`

### Dispatching JavaScript custom events
domElement.dispatchEvent(event);

ex:
`<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>JavaScript Custom Event</title>
</head>
<body>
    <div class="note">JS Custom Event</div>
    <script>
        function highlight(elem) {
            const bgColor = 'yellow';
            elem.style.backgroundColor = bgColor;

            // create the event
            let event = new CustomEvent('highlight', {
                detail: {
                    backgroundColor: bgColor
                }
            });
            // dispatch the event
            elem.dispatchEvent(event);
        }

        // Select the div element
        let div = document.querySelector('.note');

        // Add border style
        function addBorder(elem) {
            elem.style.border = "solid 1px red";
        }

        // Listen to the highlight event
        div.addEventListener('highlight', function (e) {
            addBorder(this);

            // examine the background
            console.log(e.detail);
        });

        // highlight div element
        highlight(div);
    </script>
</body>
</html>`

### Why using custom events
**The custom events allow you to decouple the code that you want to execute after another piece of code completes. For example, you can separate the event listeners in a separate script. In addition, you can have multiple event listeners to the same custom event.**

its like creating events using functions and triggering them using functions and relating them