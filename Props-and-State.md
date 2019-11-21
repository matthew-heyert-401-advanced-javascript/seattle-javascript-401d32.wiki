## State
- React components render UI based on that state
  - When state of components changes so does the component UI

*  Set State
  - The only legitimate way to update state after the initial state setup.
  ```js
  setState({ searchTerm: event.target.value })//Example
  ```

  - when you pass an object to setState, you are updating the value of the key.

* Notes
 - Update to a component state should be done using setState()
 - you can pass an object or a function to setState()





