* Use redux only when the state is needed in global context
* Use camelcase for naming variables and function
* Naming should be relevant to the functionality
* No var should be used
* Prefer const for variables which will not be changed
* Functions are prefered over class
* Add Read Me
* Whatever ui controls, we use, it should be created as a generic component in controls
* Only one base component per page with business logic, other components should only have rendering logic
* Use redux, only if it is necessary
* Use context for parent child component data sharing if necessary
* Dont use redux for api calls, unless its needed
* Dont declare global variables
* Dont use hardcoded values
* Maintain app level constants and module level constants
* Use fragments or <></> to wrap a component
* common css class should be named after the style
* Each functions can reach maximum 15 lines, if exceeded split it
* Dont use arrow functions everywhere, use it only for callback, js functions
* Use prop types