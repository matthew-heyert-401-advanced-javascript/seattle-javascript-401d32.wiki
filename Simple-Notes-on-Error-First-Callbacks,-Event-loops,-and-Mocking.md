Error First Callbacks

Why?
	• To keep js fast asynchronous code is necessary. 
Basic
	• First argument reserved for an error object.
	• Second argument reserved for successful response data

Mocking
	• The goal is to replace something we don't control with something we do. 
		○ Feature: capture calls 
		○ Feature: set return values
		○ Feature: change the implementation

Event Loop
	1. You have the call stack
	2. With asynchronous code you utilize the web apis in the browser to basically place functions in a queue, aka, the call back queue.
	3. The call back queue stores functions waiting for the call tack to complete
This process as a whole is the event loop.