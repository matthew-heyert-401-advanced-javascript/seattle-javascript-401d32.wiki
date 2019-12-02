# Context API

### Context provides a way to pass data through the component tree withouyt having to pass props down manually at every level. 
      - as opposed to parent to child

* Context can be considered global for a tree of react components
* Context is primarily used when some data needs to be accessible by many components at different nesting levels. 
    * needs to be used sparingly  because it makes component reuse difficult.


## Create a context object
```js
const MyContext = React.createContext(defaultValue);
```

## Context.Provider
```js
<MyContext.Provider value={/* some value */}>
```
Every Context object comes with a Provider React component that allows consuming components to subscribe to context changes.

Accepts a value prop to be passed to consuming components that are descendants of this Provider. One Provider can be connected to many consumers. Providers can be nested to override values deeper within the tree.

All consumers that are descendants of a Provider will re-render whenever the Provider’s value prop changes. The propagation from Provider to its descendant consumers is not subject to the shouldComponentUpdate method, so the consumer is updated even when an ancestor component bails out of the update.











