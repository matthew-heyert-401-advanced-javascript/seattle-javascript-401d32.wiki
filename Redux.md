# REDUX
#### Taking away some of the hassles faced with state management in large applications. 
1. The state of your whole application is stored in an object tree within a single Redux store
  * ONE application STATE OBJECT managed by ONE STORE
2.  if you want to update the state of your Redux application (like you do with setState in React), you need to let Redux know about that with an action.
  * State is Read-only. The only way to change the state is to emit an action. It will always have a 'type' field that describes the action you want to perform.
  ```js
  {
    type: "action you want to perform",
  }
  ```
3. To specify how the state tree is transformed by actions, you write pure reducers. 
  - reducers return your new state.

## To create a redux store we need to take state out of <App/> It will require something like 
```js
import { createStore } from "redux"; //an import from the redux library
const store = createStore(reducer);  // an incomplete solution - for now.
/// the reducer is the only mandatory argument passed into a store
```
* a 'reducer' is a reducing function that takes two parameters
      1. state
      2. action
