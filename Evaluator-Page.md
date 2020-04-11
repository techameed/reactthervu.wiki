Problem st: 
To add the evaluator with selective course and subcouse by the admin.

Jobs to be done: 
1.A text box is to be dislayed by default to enter evaluator name.
2.Course table with checkbox should be created for selecting course and dropdown for selecting subcourse.
3.Add button has to be created for adding evaluator with course/subcourse
which has to be displayed like a grid with edit and delete icons.

Possibilities:
1.If the user clicks the add button without entering evaluator name and course a popup should be displayed that 'please enter the evaluator name or please enter course'.


Implementation:
1.Create a js file for evaluator in module and name it as evaluator.component.js
2.Create a function which accepts props and return jsx.
3.Create a div element in which the textbox and course table should be present next to eachother in evaluator.component.js file.
4.Create another div element for Add button which is to be present under the first div element. 5.Create another div for the grid in which the evaluator with course/subcourse details present.