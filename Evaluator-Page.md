## Problem Statement:     
To add the evaluator with  subcourse by the admin.  
   
## Jobs to be done: 
## onLoad:

1.  Create a container Evaluator.js which uses to manage state and handle events. 
1.  Create a child component input.js and courseGrid.js and grid.js. 
1.  The input component receives props from container.
1.  The values from props are set in input .
1.  courseGrid component receives props from container.
1.  grid component receives props from container.
1.  The data gets prepopulated in grid component

## Sequence Diagram:

## onChange:

1.  Enter a parameter [evaluator name]
1.  Display a coursegrid component with selective course
1.  select a course by clicking checkbox.
1.  click the add button.
1.  Display the entered data and selected data in grid

## Sequence Diagram :
  
       
## Possibilities: 
1.   No parameters are provided in the input box by default.(user has to enter the evaluator name).
1.   Parameter contains alphanumeric values anad uppercase values.
1.   If the user clicks the add button without entering evaluator name and course a popup should be displayed that 'please 
     enter the evaluator name or please enter course'.
1.   Only after the user enters the another evaluator the grid row will add another row.


## Implementation:	






















   	
          
 

























