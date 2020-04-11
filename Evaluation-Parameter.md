
## Problem Statement: 

	To add, remove and edit a parameter in Evaluation Parameter by the User
	
## Jobs to be done :
 
   * create a container [EvaluationParameter.js] that used to manage the state and handle events
   * create a child components [Form.js] and [Table.js]
   * Form component to handle the parameters from the input field
   * Table component to set the parameters in the grid
   
## Possibilities: 

Event : onSelectButton()

Possibilities:

1. Selected button is add.

    possibilities:

        1.1. parameter not provided

        1.2. parameter is provided
             possibilities:
                1.2.1. Parameter contains alphanumeric values
                1.2.2. Parameter contains uppercase values
                    1.2.2.1. Parameter contains partial values in uppercase
                    1.2.2.2. Parameter contains all values in uppercase
                    1.2.2.3. Parameter contains all values in lowercase
                1.2.3. parameter grid contains data
                1.2.4. parameter grid is empty

2. Selected button is remove.
        possibilities:
        2.1. Only one parameter in the grid
        2.2. More than one parameter in the grid

3. selected button is edit. 
    Possibilities:
    3.1. parameter is provided
        3.1.1 Parameter contains uppercase
        3.1.2 Parameter contains alphanumeric value
    3.2. Parameter is not provided
				
## Implementation Plan:				

/EvaluationParameter.js	

	// import the required dependencies for this component
	
	import React, { Component } from 'react';
    
	// create a class based component
	import Table from './Table';
	import Form from './Form';
	import classes from 'EvaluationParameter.css';
    
	// create a class based component
	class EvaluationParameter extends Component {
		constructor() {
		super();

    // initialize the state 
    this.state = {
      parameter: '', //it receives the parameter
	  existingParameter: []  // array,that have existing parameters

	  errors:{} // If error occurs, it will store error details 
	};
    
	let validation = () => {
		
		const  patternValidator = ''; // Pattern to validate alphanumeric, uppercase/lowercase
		// If entered parameter matches with patternValidator
		if (patternValidator accepts parameter) {
		// show message "Given parameter is invalid" 
		} else {
		// parameter is valid
		// Highlight Add button
		}
	}
	
	OnAddButton = (event) => {
	     
        // validate parameter
		//will get the parameter from user
		//store the entered parameter to a variable 
		 let existingParameter = [this.state.existingParameter];

		// Push the stored parameter to the table
		existingParameter.push({ parameter: this.state.parameter });
    }
  
	render() {
		return (
			<div>
				<Form OnAddButton = { this.OnAddButton }/>
				<Table existingParameter = { this.state.existingParameter }/>
			</div>
		);
	}
}
export default EvaluationParameter;
	
	
./Form.js

	// Import the required dependancies for this component
	import React, { Component } from 'react';
	
	class Form extends React.Component {

		// render the Form to the DOM
		render() {
			return (
			<div>
				<form onAdd = { this.props.OnAddButton }>
				<input type = "text" value = { this.props.parameter } />
				<button type = "submit" value = "Add">Add</button>
				</form>
			</div>
			);
		}
	}
	export default Form;		
			
			
./Table.js
		
	//  import required dependancies  
	import React, { Component } from 'react';
    
	// create class based component
	class Table extends React.Component {
	
		// render the table to the DOM
		render() {
			
			const parameters = this.props.parameters;
			return (
			//Evaluation parameter grid with headers
			  <div>
				<table>
					<tr>
					  <th>Parameters</th>
					  <th>Action</th>
					</tr>
				</table>
			  </div>
			);
        }
    }
	export default Table;
				
				
				