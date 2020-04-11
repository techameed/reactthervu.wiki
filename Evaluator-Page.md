### Problem statement: 
* To add the evaluator with selective course and subcouse by the admin.

### Jobs to be done: 
* A text box is to be dislayed by default to enter evaluator name.
* Course table with checkbox should be created for selecting course and dropdown for selecting subcourse.
* Add button has to be created for adding evaluator with course/subcourse which has to be displayed like a grid with edit and delete icons.

### Possibilities:
* If the user clicks the add button without entering evaluator name and course a popup should be displayed that 'please enter the evaluator name or please enter course'.


### Implementation:
* Create a js file for evaluator in module and name it as evaluator.component.js
* Create a function which accepts props and return jsx.
* Create a div element in which the textbox and course table should be present next to eachother in evaluator.component.js file.
* Create another div element for Add button which is to be present under the first div element. 
* Create another div for the grid in which the evaluator with course/subcourse details present only after on click on add button.