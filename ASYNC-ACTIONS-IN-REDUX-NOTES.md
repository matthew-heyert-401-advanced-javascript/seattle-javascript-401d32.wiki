# ASYNC ACTIONS IN REDUX
### When you call an asynchronous API, there are two crucial moments in time: 
  1. the moment you start the call
  2. the moment when you receive an answer (or a timeout).
### Each requires a change in the application state. 
#### To do that, you need to dispatch normal actions that will be processed by reducers synchronously. This usually requires three different actions
  1. An action informing the reducers that the request began
  2. An action informing the reducers that the request finished successfully
  3. An action informing the reducers that the request failed.
#### Design the State Shape 

## ASYNCHRONOUS REDUX ACTION USING THUNK
#### By default actions in Redux are dispatched synchronously.
#### Redux allows for middleware that sits between an action being dispatched and the action reaching the reducers.

### Redux Thunk is a middleware that lets you call action creators that return a function instead of an action object.
* Installation
```
 yarn add redux-thunk

# or, using npm:
$ npm install redux-thunk
```


