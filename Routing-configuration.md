### Problem Statement:
	To write routing configuration for application	
### Jobs to be Done
1. Get path
2. Validate path based on user role
### Possibilities
    1. Accessing Denied Path
        Jobs to Done:
           1. Get Path
           2. Validate path based on role
           3. If path is not for role, Redirect to previous page
        Implementation:
          1. Wrap App with Browser Router from react-router-dom
          2. Define protected routes 
          3. Create validate.js to validate routes
          4. In validate.js write a method, that should be called when path is called
                *  Get role from authorization service
                *  Check the given path is allowed for user
          5. If path is denied, redirect to previous page  

    2. Random Path is given
           Jobs to be Done:
              1. Get path
              2. Validate path
              3. If path not found, show message '404 NOT FOUND'
           Implementation:
              1. Wrap App with Browser Router from react-router-dom
              2. Define routes 
              3. If random path is given, '404 NOT FOUND' message should come
    3. Accessing allowed Path
           Jobs to Done:
              1. Get Path
              2. Validate path based on role
              3. If path is for role, render corresponding component
          Implementation:
              1. Wrap App with Browser Router from react-router-dom
              2. Define protected routes 
              3. Create validate.js to validate routes
              4 . In validate.js write a method, that should be called when path is called
                   *  Get role from authorization service
                   *  Check the given path is allowed for user
              5. If path is allowed, path will direct you specified component.















	

			
	