[from https://scotch.io/tutorials/learn-to-use-the-new-router-in-expressjs-4]

let router = express.router();

We will call an instance of the express.Router(), apply routes to it, and then tell our application to use those routes. 

This is very powerful because we can create multiple express.Router()s and then apply them to our application. We could have a Router for our basic routes, authenticated routes, and even API routes.

Also works with middleware.

 router.use(function(req, res, next){};

Basically, allows express.Router() to be used multiple times to define groups of routes. Great for modularizing routes.






