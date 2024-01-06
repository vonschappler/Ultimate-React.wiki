### Optimization of React Applications:

The optmization of React Applications can be done by checking three different main fields:

- Preventing wasted renders
  - Memoizing Components with **memo**
  - Memoizing objects with **useMemo**
  - Memoizing functions with **useCallback**
  - Passing elements as children or regular props
- Improving app speed/responsiveness
  - Making use of **useMemo**
  - Making use of **useCallback**
  - Making use of **useTransition**
- Reducing the bundle size
  - Using fewer 3rd-party packages
  - Splitting the code
  - Making use of lasy loading

In order to understand what are wasted renders, let's review when a component re-render:

1. When any state changes
1. When the context which the component is subscribed changes
1. When its parent component re-renders

We also need to remember that not all re-renders produce changes in the DOM and when this happens we have then what we call **wasted render**. "Wasted renders" are not a problem at all, but they can cause peformance issues when they happen **too frequently** or when **the component** take too much time to load, because React is ment to be fast, meaning that a part of the UI does not update fast enough after any interaction coming from the user.

In order to keep track of those, we make use of the profiler tool provided by React Dev Tools.

<hr>

### Making use of the **children prop** as peformance improvement

If you have a component that is taking too long to rerender, one of the possible solutions to that is to make use of the chidlren prop as displayed below:

```javascript
// "slow" component before
import { useState } from "react";

function SlowComponent() {
  // If this is too slow on your maching, reduce the `length`
  const words = Array.from({ length: 1_000 }, () => "WORD");
  return (
    <ul>
      {words.map((word, i) => (
        <li key={i}>
          {i}: {word}
        </li>
      ))}
    </ul>
  );
}

export default function Test() {
  const [count, setCount] = useState(0);
  return (
    <div>
      <h1>Slow counter?!?</h1>
      <button onClick={() => setCount((c) => c + 1)}>Increase: {count}</button>
      <SlowComponent />
    </div>
  );
}

// "slow" component after
import { useState } from 'react';

function SlowComponent() {
  // If this is too slow on your maching, reduce the `length`
  const words = Array.from({ length: 5_000 }, () => 'WORD');
  return (
    <ul>
      {words.map((word, i) => (
        <li key={i}>
          {i}: {word}
        </li>
      ))}
    </ul>
  );
}

function Counter({ children }) {
  const [count, setCount] = useState(0);
  return (
    <div>
      <h1>Slow counter?!?</h1>
      <button onClick={() => setCount((c) => c + 1)}>Increase: {count}</button>
      {children}
    </div>
  );
}

export default function Test() {
  return (
    <div>
      <Counter>
        <SlowComponent />
      </Counter>
    </div>
  );
}
```

> IMPORTANT:
>
> This technique can be used only because components passed as **children props** are created before the first render of the parent component and they are not affected by any parent state changes if they do not consume any of those states inside itself.

<hr>

### What's **memoization**?

Memoization is an optimization technique that executes a pure function once and saves the result in memory. If we try to execute the same function again, with the same arguments as the before, the previous saved result will be returned without the need of executing the function again.

In React, memoization is done by three different ways that will improve app speed and responsiveness while preventing wasted renders:

- Memoizing **components** with **memo**
- Memoizing **objects** with **useMemo**
- Memoizing **functions** with **useCallback**

#### The **memo** function:

The **memo function** is used to create 'memoized' components that will not renender when its parent re-render, as long as the props passed to it remains the same between renders.

Usually, React, by default, would re-render any child components but by using **memo** to create components the memoized components will only re-render **IF new props** are passed to it.

It's important to remember though, that memoized components are still re-rendered if it's own state changes or when any context which it's subscribed to changes because in those situatios the component will always have new data to be displayed on UI.

Making use of **memo** only makes sense when the component has slow rendering (also called a "**heavy**" component) or when the component is re-rendered too frequently **with the same props**.

In order to make use of the **memo** function, we simply import it from React then wrap all the component code inside the function call, while storing it into a variable, since the function will return the component as a value, just as displayed below:

```javascript
import { memo } from 'react';

// some code here

const MemoizedComponent = memo(function (props) {
  // slow component with props code here
});

function App() {
  return <MemoizedComponent props={props} />;
}

export default App;
```

#### The **useMemo** and **useCallback** hooks:

We already know that when a component re-renders, EVERYTHING is recreated, including objects and functions defined inside that component, which means that a new render will always create a new object or function if their code are the same.

We also know that, in **Javascript**, even though two objects and functions look like the same, they are different because they are stored into different places of the cache/memory.

So, that means that if any object or function is passed as a prop to a component, the child components will always see them as a new set o props on each re-render and as discussed before, **memo** just works when the props passed to a component are the same between renders.

In order to fix this and prevent wasted renders when objects and functions are passed as props, React provides two hooks so those also be memoized:

- **useMemo**
  - Memoize values
- **useCallback** (special case of useMemo)
  - Memoise functions

Both **useMemo** and **useCallback** have dependecy arrays, just like the **useEffect** hook, meaning that whenever any of this dependency changes a new value needs to be created and stored back on the cache as the new memoized value.

In short, this works exactly as the **memo** function, but with different kinds of inputs - instead of props, the inputs are values and functions.

When to use those?

1. When props are objects or functions, in order to prevent wasted renders, in juction with **memo**
1. When we wish to avoid expensive re-calculates on every render, by preserving the result of this calculations between renders
1. To avoid infinite **useEffect** loops - for example, which can happen when some values are part of dependency arrays of other hooks

The way to use those two hooks is specified in the snippet of code below:

```javascript
import { memo, useMemo, useCallback } from 'react';

// some code here

// the array of dependencies works on the same way as it would work on useEffect hook,
// so passing '[]' means the useMemo hook will run only on the initial render of
// the component that depends on it.
const propObj = useMemo(() => {
  return {
    prop1: val1,
    prop2: val2,
  };
}, []);

// the array of dependencies works on the same way as it would work on useEffect hook,
// so passing '[]' means the useCallback hook will store the function during the initial render of
// the component that depends on it.
const handleCallback = useCallback((params) => {
  // do something with params
}, []);

const MemoizedComponent = memo(function (props) {
  // slow component with props code here
});

function App() {
  return <MemoizedComponent props={propObj} callBack={hadleCallback} />;
}

export default App;
```

#### Preventing **wasted re-renders** in **Contexts**:

Preventing wasted re-renders in Context is something to be done only if the three conditions below are true at the same time:

- The states defined inside the context have changes too frequently
- The states defined have too many consumers
- The Application is slow or laggy (the most important)

This optmization can be really confusing because it depends on lots of factors, such as, how the application was built, how the context was coded and what it's passed into the context, for example meaning there is not a clear recipe on how to optmize the context.

There are though some good practices which can be used when the 3 conditions listed above are true at the same time, as described below:

1. Make use of the **children** prop or memoize the direct descendants of the context, by making use of the **memo** function on those descendants components
1. Memoize the value object passed by and to the context making use of **useMemo**
1. Create one context per state or states which are linked each other

<hr>

### **Bundle Size** and \*\*Code Splitting:

The **Bundle** is a huge JavaScript file which contains the **entire application code**. When a client makes a request to a server, this bundle is sent to it, loading the entire Application at once, turning it into a SPA.

This file is called **Bundle** because this file is created by a bundler tool such as Webpack (used by create-react-app) or Vite.

The **Bundle Size** is the amount of JavaScript that users have to download to start using the application, meaning that one of the mist importat things to be considered is this size, which will, for smaller bundle sizes, take less time to download.

In order to optmize this bundle size, we make use of a tecnique called **code splitting**, which breaks the bundle into small parts which will be downloaded by the client as they need ("lasy loading").

#### How to split the bundle code (lasy loading components) :

- Splitting code on the router level:

This means that the code will be splitted on the router component, making it so that "page" loads separetedly. Note that this technique can be applied to any component, but most coders out there mase use of it on the router level.

```javascript
import { lazy, Suspense } from 'react';
import Loader from 'path/to/Loader';
// some code here

const Component1 = lazy(() => import('path/to/Component1'));

// some more code here

function App() {
  return (
    <Suspense fallback={<Loader />}>
      <Component1 />
    </Suspense>
  );
}
```

More details about the **Suspense API** provided by modern React will come in later sections. What's important to notice here is that this fallback prop passed to Suspense will render any functional component defined, usually a loader, to indicate the user that something is happening in the background while the required files which are lasy loading are still being downloaded.

> Take not that those chunks of files will be downloaded only once and when needed, meaning that the **Suspense API** will take effect ONLY on the first time that component which is going to be lazy loaded needs to be downloaded.

<hr>

### Does and don't checklist for optimization:

| Do                                                                                 | Don't...                                                                                                                       |
| ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| find performance bottlenecks using the Profiler tool and visual inspection         | optmize prematurely                                                                                                            |
| fix real peformance issues                                                         | optmize anything if there is nothing to optmize                                                                                |
| memoize expensive re-renders                                                       | wrap all components in **memo()**                                                                                              |
| memoize expensive calculations                                                     | wrap all values in **useMemo()**                                                                                               |
| optimize context if it has many consumers and states on it change too often        | wrap all functions in **useCallback()**                                                                                        |
| memoize context value, direct children of the context or create separated contexts | optimize context if it's not slow and does not have many consumers (one for the current value and other for the updated value) |
| implement code splitting and lazy loading for SPA routes / components              | **The above can impact performance instead of improving it**                                                                   |

<hr>

### Rules and guidelines for effectivelly use the **useEffect** hook:

- Every **state variable** and **prop** used inside the effect **MUST** be included in the dependency array
- All **reactive values** MUST be included in the dependency array, meaning that any **functions** or **variables** that make reference to other reactive values. Doing so we prevent stale closures in our code.
  > **Reactive values** are values that somehow are connected to state, props or contexts
- Dependencies choose themselves - **NEVER** ignore exhaustive-deps ESLint rule
- Do NOT use **objects** or **arrays** as dependencies.
  > Remember that objects are recreated on each render (React uses the triple check operator on renders and re-renders, meaning that, for example `{} !== {}`, since the left side of the operator have a different reference than the right side of the operator)
- The rules above also apply to any hook that makes use of a dependecy array.

#### Removing unnecessary dependencies:

- Function dependencies:
  1. Move the function **into the effect**
  1. If the function is needed in multiple places, then **memoize it** with **useCallback**
  1. If the function doesn't reference any **reactive value**, move it **out of the component**
- Object dependencies:
  1. Include **only the needed properties** of the object (as long as they are primitive values, such as **strings** or **numbers**)
  1. If this does not work, try **memoizing** or **moving** the object out of the component
- Additional tips:
  1. If you have **multiple related react values** as dependencies, make use of **useReducer**
  1. There is no need to include **setter** functions provided by **useState** and **dispatch** provided by **useReducer** in this array, since React guarantees them to be stable across renders
- Effects should be used only as **last resort** when no other possible solution makes sense or works with the codebase
  1. Avoid using it to **respond to an user event**: those should be handled by handler functions, even if a side effect is created by the handlers
  1. Avoid using it when **fetching data on component mount**: libraries such as **React Query** should be used instead
  1. Avoid using it to **syncronize related state changes**: make use of derived states and event handlers.

<hr>

### Closures in Effects:

In JavaScript, closure relates to the fact that a function captures all the variables from it lexic scope (from the place it was defined, at the time the funcion was created).

React relies **HEAVILY** in this concept, and this is true specially on **useEffect** hooks. When a function is created during the initial render, (also called snapshot) a closure with the current state and props is created with it. So any function which is not recreated by re-renders, still has access to the previous snapshot of state and props (and in the case of initial renders, the initial snapshot).

Effects/functions that don't receive updates on states and props are called in React **stale closures**, meaning that any state/props updates wont trigger a re-render on the application and the values inside those effects will remain outdated.

This is why hooks have dependecy arrays. Hooks "can't see" all the values on which a function depends on, meaning that if nothing is passed as arguments for the dependency array to a hook, it will keep the previously saved/created snapshot. Passing arguments (the variables of functions) to the dependency array will then indicate that the function has a new set of values and so, it needs to trigger a re-render in order to synchronize states and props with the application, allowing the effect to capture a new snapshot for the new values, eliminating all stale closures.

So, to sumarize, stale closures happen when a hook depends on a variable/state which is updated on the application and this variable/state is not defined as part of the depencency array of the hook, causing the application to not be in full synchronization, as it should be.
