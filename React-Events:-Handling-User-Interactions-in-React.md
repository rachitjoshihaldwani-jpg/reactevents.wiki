
# Introduction

[React events](https://www.tpointtech.com/react-events) are an essential part of building interactive web applications. They allow applications to respond to user actions such as clicking a button, typing into an input field, submitting a form, moving the mouse, or pressing a keyboard key.

React provides an event-handling system that works similarly to events in the HTML DOM while offering a syntax designed specifically for JSX.

**What Are React Events?**

An event is an action triggered by a user or by the browser. Common examples include:

Clicking a button
Typing text into an input field
Submitting a form
Moving the mouse
Pressing a keyboard key
Changing the size of a browser window

In React, event handling is commonly performed by passing a function to an event handler such as onClick, onChange, or onSubmit.

**React Synthetic Events**

React uses a system called Synthetic Events. A Synthetic Event provides a wrapper around the browser's native event system and gives React applications a consistent event interface.

For example:

function App() {
  function handleClick() {
    alert("Button clicked!");
  }

  return (
    <button onClick={handleClick}>
      Click Me
    </button>
  );
}

export default App;

When the user clicks the button, the handleClick() function is executed.

React Events vs HTML Events

There are a few important differences between event handling in traditional HTML and React.

**1. React Uses camelCase**

HTML commonly uses lowercase event attributes:

<button onclick="showMessage()">Click Me</button>

React uses camelCase:

<button onClick={showMessage}>Click Me</button>

For example:

<input onChange={handleChange} />

Here, onChange is written using camelCase.

**2. React Passes a Function**

In JSX, you normally pass a function as the event handler rather than writing JavaScript code as a string.

<button onClick={handleClick}>
  Click Me
</button>

This makes event handling easier to organize and reuse.

Handling the onChange Event

The onChange event is frequently used with form controls.

Consider this example:

import React, { useState } from "react";

function App() {
  const [name, setName] = useState("");

  function handleChange(event) {
    setName(event.target.value);
  }

  return (
    <div>
      <h2>React Event Example</h2>

      <label>Enter your name: </label>

      <input
        type="text"
        value={name}
        onChange={handleChange}
      />

      <h4>You entered: {name}</h4>
    </div>
  );
}

export default App;

Whenever the user enters or changes text, onChange calls handleChange(). The value can then be accessed through event.target.value.

Using preventDefault() in React

Sometimes an event's default browser behavior needs to be prevented. React provides the preventDefault() method for this purpose.

For example:

function ActionLink() {
  function handleClick(event) {
    event.preventDefault();
    console.log("Link clicked");
  }

  return (
    <a href="#" onClick={handleClick}>
      Click Me
    </a>
  );
}

export default ActionLink;

Here, event.preventDefault() prevents the browser from performing the link's default action.

Unlike traditional HTML event handlers, React does not use return false to prevent the default behavior. Instead, preventDefault() should be called explicitly.

**Passing Arguments to Event Handlers**

Sometimes an event handler needs additional information.

function App() {
  function showMessage(name) {
    alert("Hello " + name);
  }

  return (
    <button onClick={() => showMessage("Alex")}>
      Click Me
    </button>
  );
}

export default App;

An arrow function can be used when an event handler needs to receive an additional argument.

**Why Are React Events Important?**

React events are important because they make applications interactive and responsive. They can be used to:

Handle user input
Create interactive buttons
Validate forms
Update component state
Respond to keyboard actions
Build menus and interactive interfaces
Control application behavior based on user actions

**Conclusion**

React Events provide a simple way to make React applications interactive. Developers can respond to clicks, keyboard input, form changes, mouse actions, and many other events by attaching event-handler functions to JSX elements.

Understanding events such as onClick, onChange, and onSubmit is an important step for anyone learning React. The React Events tutorial on TPoint Tech also provides examples covering Synthetic Events, JSX event syntax,preventDefault(), and event handling with input fields.