## Problem Statement: 
To add the evaluator with  subcouse by the admin.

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


## Implementation:
    ./Evaluator.js
           import required dependencies from the component
      	   //import React, { Component } from 'react';    
    Create a class based component.
    	  //import Table from '../controls/Table.js';
          //import Form from './controls/Form.js';
   	  //import classes from 'Evaluator.css';
    Create a class based component
    class Evaluator extends Component {
          constructor() { 
    Initialize the state which receives the evaluators from 
    exixting evaluators.
           this.state = {
              evaluator:'',
    It receives the evaluator.
     Enable button if entered values id true 
           disableAddButton: true // false disable
    create a array that has existing evaluator names
           existingEvaluator: [];
    If error occurs it stores in 
           errors: {}
    };
    
    //Validation.
           let validateEvaluatorName = () => {
    Create a const patternValidation to validate alphanumeric, 
           const patternValidation = "[a-ZA-Z]";
    If entered evaluator name matches with patternValidation.
            if(validation accepts evaluator) {
    display message"Given evaluator is valid"
            } else {
            evaluator is invalid,highlights add button
            }
         } 
    Create a div element for table to select course with checkbox 
    with const course.
             <div>
                <table>
                      ...
                </table>
             <div>
    Create render() to render the table to DOM.
    
    Event: 
    A click on add button will call event
          AddButton = (event) => {
    To validate the evaluator from user 
    The evaluator name in the input field and subcourse is saved using setstate
          this.setState ({ evaluator:event.target.value })
    To validate evaluator, enable the add button
          this.setState({ enabled: true});
    Will get the evaluator from the user and store the 
    entered evaluator name to the variable.
          let existingEvaluator = [this.state.evaluator];
    To push the stored evaluator to the table.
          existingEvaluator.push ({evaluator:this.state.evaluator });
         }
     Now render the form and table in a div element
         render() {
	      return (
	            <div>
	               <Form Submit = {this.AddButton/>
                 will get the evaluator already exists in the table
                       <Table existingEvaluator = { this.state.existingEvaluator }/>
	          </div>
	      );
          }
    } export default Evaluator;

      ..//controls/Form.js

      import React, { Component } from 'react';
      class Form extends React.Component {
      render the Form to the DOM
	render() {
		return (
		<div>
                     <form>
			<input type = "text"  placeholder="Enter Evaluator Name"
                                            value = { this.props.evaluator } onChange = { this.props.AddButton } />
                     //course gets selected by clicking on checkbox	
                          <input type="checkbox" id="course" name="Course" checked>
                          <label for="course">Course</label>             
                                   //Add button gets Highlighted when input parameter is valid
				<Button class="Button color changes" 
                                            Add={this.AddButton}
                                            enabled={this.state.enableAddButton}
				</Button>
			</form>
		</div>
		);
	}
       export default Form;
      
       ..//controls/Table.js
        Create a Table.js as common grid component in controls 
        folder which can be used across screens.
              import React, { Component } from 'react';
        Create a class
              class Table extends React.Component {
                 renderHeadingRow = (cell, cellIndex) => {
        const {headings} = this.props;

               return (
             <div
        
	key={`evaluator-${cellIndex}`}
        content={Evaluator name[cellIndex]}
        
	key={`course-${cellIndex}`}
        content={Evaluator name[cellIndex]}
 
 	key={`Actions-${cellIndex}`}
        content={icons[cellIndex]}
       
      </div>
     )
     };
  
  renderRow = (_row, rowIndex) => {
    const {rows} = this.props;

    return (
      <tr key={`row-${rowIndex}`}>
        {rows[rowIndex].map((_cell, cellIndex) => {
          return (
            <Cell
              key={`${rowIndex}-${cellIndex}`}
              content={rows[rowIndex][cellIndex]}
            />
          )
        })}
      </tr>
    )
  };

  render() {
    const {headings, rows} = this.props;

    this.renderHeadingRow = this.renderHeadingRow.bind(this);
    this.renderRow = this.renderRow.bind(this);

     const tableheadingRow = (
      <tr key="heading">
        {headings.map(this.renderHeadingRow)}
      </tr>
    );

    const tablebodyRow = rows.map(this.renderRow);
    
    return (
      <table className="Table">
        <tableheading>{tableheadingRow}</thead>
        <tablebody>{tablebodyRow}</tbody>
      </table>
    );
  }
}         


























