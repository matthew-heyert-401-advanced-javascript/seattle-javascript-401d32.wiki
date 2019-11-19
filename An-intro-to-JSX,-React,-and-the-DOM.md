# JSX Briefly
* Produces React "elements" 
* React separates concers with loosely couple units called "components"
- Examples

```js
const name = 'matt';
const element = <h1> Hello, {name}</h1>;
// You can put any valid JS expression inside the curly braces in JSX
ReactDOM.render(
  element,
  document.getElementById('root')
);

```
- an element describes what you want to see on the screen.
```js
const element = <h1>Hello, World!</h1>;
```

- elements or what components are made of...more on that later

* Rendering to the DOM
  - Need an HTML file with a <div id="root"></div>
    - everything inside this div will be managed by ReactDOM.
    - usually just a single root DOM node
  - In the js somewhere, you need something like
  ```js
  const element = <h1>Hello world!</h1>;
  ReactDOM.render(element,
  document.getElementById('root));
  ```