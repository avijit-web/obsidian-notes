#frontend #react #javascript 

# React Event Handling --- Explained in Easy Language

  

This note explains the event system from the video in a simpler order.

The most important part is **Point 3: the order in which native and

React event handlers run**.

  

------------------------------------------------------------------------

  

## 1. First, what happens when you click a button?

  

Imagine this React component:

  

``` jsx

function App() {

  return (

    <div onClick={() => console.log("Parent React")}>

      <button onClick={() => console.log("Button React")}>

        Click me

      </button>

    </div>

  );

}

```

  

There are two React click handlers:

  

-   One belongs to the parent `<div>`.

-   One belongs to the `<button>`.

  

When you click the button, both handlers run because the click event

bubbles from the button towards its ancestors.

  

But there is an important detail: **React does not normally attach a

separate native click listener to every button and every parent

element.**

  

## 2. Event delegation: where does React listen?

  

The browser has its own event system. React uses that system, but it

handles many events centrally.

  

Suppose the DOM looks like this:

  

``` html

<div id="root">

  <div id="parent">

    <button>Click me</button>

  </div>

</div>

```

  

When you create a React root:

  

``` jsx

const root = createRoot(document.getElementById("root"));

root.render(<App />);

```

  

React registers click listeners on the **root container**. In the

example from the video, it registers one for the capture phase and one

for the bubble phase.

  

It does not need to attach a native click listener to each button.

  

Think of the root as a reception desk:

  

-   A click happens somewhere inside the app.

-   The browser event travels through the DOM.

-   When it reaches the root, React receives it.

-   React works out which React handlers should run.

  

That approach is called **event delegation**.

  

> Important: React handlers still belong to the elements in your JSX. It

> is the underlying native browser listeners that are delegated to the

> root.

  

------------------------------------------------------------------------

  

## 3. The confusing part: what is the actual order?

  

This is the most important section.

  

The video adds two ordinary browser listeners as well as the React

handlers:

  

``` jsx

function App() {

  return (

    <div

      onClickCapture={() => console.log("1. Parent React capture")}

      onClick={() => console.log("4. Parent React bubble")}

    >

      <button

        onClick={() => console.log("3. Button React")}

        ref={(node) => {

          if (node && !node.dataset.listenerAdded) {

            node.dataset.listenerAdded = "true";

  

            node.addEventListener("click", () => {

              console.log("2. Button native");

            });

          }

        }}

      >

        Click me

      </button>

    </div>

  );

}

```

  

And somewhere outside the component:

  

``` js

document.addEventListener("click", () => {

  console.log("5. Document native");

});

```

  

For this example, assume the React root is the outer container that

contains the parent and button.

  

### First: understand the two journeys

  

A browser click has two main journeys:

  

1.  **Capture phase:** travels from the outside towards the clicked

    element.

2.  **Bubble phase:** travels from the clicked element back out towards

    the document.

  

A simplified picture:

  

``` text

                 CAPTURE

                    ↓

                 document

                    ↓

                  #root       ← React's capture listener

                    ↓

                parent div

                    ↓

                  button     ← The click happens here

                    ↑

                 BUBBLING

                    ↑

                parent div

                    ↑

                  #root       ← React's bubble listener

                    ↑

                 document     ← Native document listener

```

  

The button's native listener runs at the button itself, when the event

reaches that button.

  

### Now follow one click, step by step

  

**Step 1 --- The event travels down during capture.**

  

The browser starts outside the app and travels towards the button.

  

When it reaches `#root`, React's native capture listener runs. React

then executes the relevant React capture handlers.

  

Output:

  

``` text

1. Parent React capture

```

  

**Step 2 --- The event reaches the button.**

  

The browser now runs native listeners attached directly to the button.

  

Output:

  

``` text

2. Button native

```

  

Notice: this happens before the button's React `onClick`.

  

Why? Because React's delegated bubble listener is not on the button. It

is on the root, which the event has not reached yet.

  

**Step 3 --- The event travels upwards and reaches the root.**

  

The browser event bubbles from the button to its parent and then to

`#root`.

  

At `#root`, React's native bubble listener runs. React checks which

React `onClick` handlers should execute and dispatches them in React's

bubbling order:

  

-   Button React handler first.

-   Parent React handler second.

  

Output:

  

``` text

3. Button React

4. Parent React bubble

```

  

**Step 4 --- The event continues upwards to document.**

  

React has finished handling the event. If nobody stopped propagation,

the native browser event continues upwards.

  

The native document listener runs.

  

Output:

  

``` text

5. Document native

```

  

### Final output

  

``` text

1. Parent React capture

2. Button native

3. Button React

4. Parent React bubble

5. Document native

```

  

### The one rule to remember

  

For this setup:

  

-   A native listener **below the root** (for example, on the button)

    runs before React's delegated bubble handlers.

-   React's bubble handlers run when the event reaches the root.

-   A native listener **above the root** (for example, on `document`)

    runs after React's bubble handlers.

  

This is the whole reason for the surprising order.

  

### Why does React run the button handler before the parent handler?

  

Because React follows the normal bubbling order when it dispatches its

own handlers:

  

``` text

Button → Parent → Grandparent

```

  

The browser's native event has reached the root, but React can still

work out the original target and which React handlers belong to the path

from that target upwards.

  

So React does not need a native listener on the button to run the

button's React `onClick`.

  

**Think of it this way:** the browser carries the message to the root.

React receives the message there, looks at where it started, and then

calls the relevant React handlers in the correct order.

  

------------------------------------------------------------------------

  

## 4. Why can `stopPropagation()` cause a React handler not to run?

  

Now the execution order should make this easier.

  

### Case A: a React handler stops propagation

  

``` jsx

<button

  onClick={(event) => {

    console.log("React button");

    event.stopPropagation();

  }}

>

  Click me

</button>

```

  

The event reaches the root. React runs the button handler.

`stopPropagation()` tells the browser not to continue bubbling the

native event.

  

Therefore, a native listener on `document` will not run.

  

### Case B: a native listener on the button stops propagation

  

``` js

button.addEventListener("click", (event) => {

  event.stopPropagation();

});

```

  

Remember the order:

  

1.  The event reaches the button.

2.  The native button listener runs.

3.  The event would normally continue to the root.

4.  But `stopPropagation()` stops it at the button.

  

The event never reaches the root. React's delegated listener never

receives it.

  

So the React `onClick` may never run.

  

This is why mixing React with older libraries or third-party widgets

that attach native listeners can sometimes cause surprising bugs.

  

------------------------------------------------------------------------

  

## 5. Native events and React SyntheticEvents

  

When you write:

  

``` jsx

function handleClick(event) {

  console.log(event);

  console.log(event.nativeEvent);

}

```

  

-   `event` is React's **SyntheticEvent**.

-   `event.nativeEvent` is the underlying browser event.

  

A SyntheticEvent gives React a consistent event interface.

  

Two useful properties:

  

  -----------------------------------------------------------------------

  Property                            Meaning

  ----------------------------------- -----------------------------------

  `event.target`                      The element where the event

                                      originally happened

  

  `event.currentTarget`               The element whose handler is

                                      executing right now

  -----------------------------------------------------------------------

  

Example: if you click a button inside a parent div, the target is the

button. While the parent's React handler is running, the current target

is the parent div.

  

------------------------------------------------------------------------

  

## 6. A few special React event behaviours

  

These are additional details from the video. Learn them after

understanding event delegation and execution order.

  

### React `onChange`

  

For a text input, React's `onChange` runs as the user types:

  

``` jsx

<input onChange={(event) => console.log(event.target.value)} />

```

  

The browser's native `change` event for a text input usually fires when

the value is committed, commonly when the input loses focus.

  

React makes its `onChange` behave more like an immediate input-change

notification.

  

### React `onFocus` and `onBlur`

  

Native browser `focus` and `blur` events do not bubble in the usual way.

  

React's `onFocus` and `onBlur` do bubble through the React event system.

This makes it easier for a parent component to respond when a child

input gains or loses focus.

  

### React `onScroll`

  

React's `onScroll` does not bubble in modern React (React 17 and later).

A parent's `onScroll` does not automatically run just because an inner

scrollable element was scrolled.

  

------------------------------------------------------------------------

  

## 7. React 16 versus React 17 and later

  

The video briefly discusses the history.

  

  -----------------------------------------------------------------------

  Behaviour               React 16                React 17 and later

  ----------------------- ----------------------- -----------------------

  Delegated event         Generally attached to   Attached to the React

  listeners               `document`              root container

  

  Event pooling           Used                    Removed

  

  Reading an event later  Could require           Works without

  in a timeout            `event.persist()`       `persist()`

  

  React `onScroll`        React simulated         Does not bubble

  bubbling                bubbling                

  -----------------------------------------------------------------------

  

You do not need to memorize every historical detail immediately. The

most useful change to understand is that React 17 moved delegated

listeners from `document` to the root container.

  

------------------------------------------------------------------------

  

## 8. Quick revision

  

1.  **Event delegation:** React uses listeners on the root rather than

    attaching a native listener to every element.

2.  **Capture:** The event travels from the outside towards the clicked

    element.

3.  **Bubble:** The event travels from the clicked element back towards

    the outside.

4.  **SyntheticEvent:** React's wrapper around the browser's native

    event.

5.  **Execution order:** In the example, React capture runs at the root

    during capture; a native button listener runs at the button; React

    bubble handlers run at the root; a native document listener runs

    afterwards.

6.  **`stopPropagation()`:** A native listener on the button can stop

    the event before it reaches React's root listener.

7.  **React 17+:** Delegated listeners are attached to the root, and

    event pooling is gone.

  

## 9. Small practice exercise

  

Before reading the answer, predict the output:

  

``` jsx

<div

  onClickCapture={() => console.log("A")}

  onClick={() => console.log("D")}

>

  <button

    onClick={() => console.log("C")}

    ref={(node) => {

      if (node && !node.dataset.ready) {

        node.dataset.ready = "true";

        node.addEventListener("click", () => console.log("B"));

      }

    }}

  >

    Click

  </button>

</div>

```

  

Assume a native listener on `document` logs `"E"` and the React root

wraps this parent.

  

**Answer:**

  

``` text

A

B

C

D

E

```

  

The order is the same pattern explained in Section 3. Try changing the

native button listener to call `event.stopPropagation()` and predict

which logs remain.

  

------------------------------------------------------------------------

  

**Final takeaway:** The browser handles the physical event journey

through the DOM. React listens at the root, receives the event there,

and then calls the appropriate React handlers. Once you understand that

separation, the unusual execution order makes sense.