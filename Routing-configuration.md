# Problem Statement:
	To write routing configuration for application	
# Jobs to be Done
1. Create Protected Route
2. Validate route based on permission
# Implementation Plan
## Create Protected Route
1. Create protectedRoute.component.js in shared module
2. Create component **ProtectedRoute**
3. Pass arguments like component as **Component**, **role**, **path**, properties of component using rest operator **..rest**
4. **ProtectedRoute** should return a **Route**
## Validate route based on permission
1. Import **'path.json'** file as **permission** from shared module's configuration file
2. Define a **validatePath** method in protectedRoute.component.js
3. Pass **permission**, **role**, **path** as arguments to **validatePath** method
4. In **validatePath(permission, role, path)**
    1. Create a for-loop to check whether given path is allowed for user
    2. Inside loop initialize variable **'index = 0'**
    3. Then condition, **'index'** should less that length of given role's path length
    4. Check whether given path is for user
    5. If path is for user, then return true
    6. Else return false
5. Get the return value by invoking **validatePath(permission, role, path)** and store in a variable **isAllowed**
6. Pass **path** and **properties of component** to **Route** in render() method of ProtectedRoute component.
7. If **isAllowed** is **true**, then render **<****Component****>** 
8. And Pass **props** to **<****Component**** {..****props******}**>**
9. Else Redirect to '/' page 