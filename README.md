1.  What is JSX, and why is it used?
    => **JSX (JavaScript XML)**
    JSX is a syntax extension for JavaScript used in React which allows developers to write HTML-like code inside JavaScript.It is uesd to make the code easier to write and read.

    **why used**
    Makes code more readable .
    Allows embedding JavaScript logic directly inside UI markup.
    Transpiles to regular JavaScript which React can understand.

2.  What is the difference between State and Props?
    =>
    **State**
    * can change within component .
    * managed by component itself .
    * it ised to store local component data.
    * it can change over the course of time.
    **Props**
   * passed from parent.
   * Manged by parent component .
   * U sed to pass data to child.
3.  What is the useState hook, and how does it work?
    Its a  React hook to add state in functional component.
    **How it works**
    The current state value.
    A function to update that stat.

4.  How can you share state between components in React?
    =>
    **Lift State Up**
    Move the shared state to the nearest common parent and pass it down via props.
    **React Context API**
    Provides a way to share global state without prop drilling.
    **State Management Libraries**
    For complex apps , libraries like Redux , Zustand are often used

5.  How is event handling done in React?
    =>
    Event handling in React is similar to DOM events but follows camelCase naming.
    Instead of strings ,you pass a function as the event handler.
    Functions are usually written inline or defined separately.
    **Example**
    function Button() {
    function handleClick() {
    alert("You clicked");
    }

    return <button onClick={handleClick}>Kick me</button>;

    }

<p className="text-2xl">Resolved</p>
            <p className="font text-7xl">{resolvedCount.length}</p>
