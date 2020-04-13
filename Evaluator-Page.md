##   Problem Statement: 
To add the evaluator with selective course and subcouse by the admin.

  ## Jobs to be done:
1.  Create a container Evaluator.js which uses to manage state and handle events. 
1.  Create a child component in which a text box is to be dislayed by default to enter evaluator name ,the component 
    handle parameters from the input field .
1.  Create another child component in which Course table with checkbox should be created for selecting course and 
    dropdown for selecting subcourse.
1.  Add button has to be created for adding evaluator with course/subcourse which has to be displayed like a grid with 
    edit and delete icons.

  ## Possibilities:
1.   No parameters are provided in the input box by default.(user has to enter the evaluator name).
1.   Parameter contains alphanumeric values anad uppercase values.
1.   If the user clicks the add button without entering evaluator name and course a popup should be displayed that 'please 
     enter the evaluator name or please enter course'.
1.   Only after the user enters the another evaluator the grid row will add another row.


##   Implementation:
*      ./Evaluator.js
*      import required dependencies from the component
*   	   //import React, { Component } from 'react';
    
*  Create a class based component.
*  	  //import Table from './Table';
*  	  //import classes from 'Evaluator.css';
* 1.  The class evaluator extends Component
* 1.  Add a constructor() to this class
* 1.  Initialize the state which receives the evaluators from exixting evaluators.
*     Validation.
* 1.  Create a const validator to validate the pattern to alphanumeric value
* 1.  The entered parameter should match with validator.
* 1.  else {
*  	  //evaluator in invalid.
* 1.  Create a div element for table select course with checkbox with const course.
* 1.  Create render() to render the table to DOM.
* 1.  Create add button, highlight add button.
* 1.  AddButton = (event) =>
*     To validate the evaluator from user and to store evaluator to the table.
*     } export default evaluator;
* 1.  	 ./Table.js
*  	 //import required dependencies
*  	 //import React, { Component } from 'react';
* 1.  class Grid extends React.Component {
* 1.  render the grid into DOM render() {
* 1. 	 //const evaluator = this.props.evaluator
*   	 //const course = this.props.course;
* 1.  Return course grid with headers
* 1.  Create a div element for the grid
  	<div>
  	    <table>
  		<tr>
  		    <th>evaluator name</th>
  		    <th>course/subcourse</th> 	 
  		    <th>Actioins</th>
 		 </tr>  	
  	     </table>
  	</div>
  1.  export default Table;























