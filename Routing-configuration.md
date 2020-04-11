# Problem Statement:
	To write routing configuration for application	
# Jobs to be Done
1. Create Protected Route
2. Validate route based on user role
# Implementation Plan
## Create Protected Route
1. Created protectedRoute.component.js in shared module
2. Create component **ProtectedRoute**
3. Pass arguments like component as **Component**, **role**, **path**, properties of component using rest operator **..rest**
4. **ProtectedRoute** should return a **Route**
## Validate route based on user role
1. Pass **path** and **properties of component** to **Route** in render() method of ProtectedRoute component.
2. If role is allowed for user, then render **<****Component****>** 
3. Pass **props** to **<****Component**** {..****props******}**>**
3. Else Redirect to '/' page 