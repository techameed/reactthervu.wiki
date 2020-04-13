## Problem Statement:

	To add, remove and edit a parameter in Evaluation Parameter by the User

## Jobs to be done :

   * create a container [EvaluationParameter.js] that used to manage the state and handle events
   * create a child components [Form.js] and [Table.js]
   * Form component to handle the parameters from the input field
   * Table component to set the parameters in the grid

## Possibilities:
### Event : OnAddButton()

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
				
### Event : OnRemove()

Possibilities:

	1. Selected button is remove.

		possibilities:
			1.1. Only one parameter in the grid
	
			1.2. More than one parameter in the grid

### Event : OnEdit() 

Possibilities:
	1. selected button is edit.

		Possibilities:
		1.1. parameter is provided
			1.1.1 Parameter contains uppercase/lowercase
			
			1.1.2 Parameter contains alphanumeric value

		1.2. Parameter is not provided


## Implementation Plan:

/EvaluationParameter.js

	// import the required dependancies for this component
	import React, { Component } from 'react';

	// create a class based component
	import Grid from '../controls/Grid/Grid.js';
	import InputField from '../controls/InputField/InputField.js';
	import classes from 'EvaluationParameter.css';

	// create a class based component
	class EvaluationParameter extends Component {
		constructor() {
		super();

    // initialize the state
    this.state = {
      parameter: '', //it receives the parameter
	  disableAddButton: true  //Enable or disable button accordingly
	  existingParameter: []  // array,that have existing parameters
	  errors:{} // If error occurs, it will store error details
	};

	let validation = () => {

		const  patternValidator = "[a-zA-Z]+"; // Pattern to validate alphanumeric, uppercase/lowercase
		// If entered parameter matches with patternValidator
		if (patternValidator accepts parameter) {
		// parameter is valid
		} else {
		// show message "Given parameter is invalid" 
		}
	}
	
	// a click  on the input field and starts typing, will call this eventHandler
	OnAddButton = (event) => {
		
		//the current text in the input field is saved to state using setstate 
		this.setState({ parameter: event.target.value })

        // validate parameter
		//Disable the add button
		this.setState({ disabled: false });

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


../controls/InputField/InputField.js

	// Import the required dependancies for this component
	import React, { Component } from 'react';

   // create a class-based component
	class InputField extends React.Component {

		// render the Form to the DOM
		render() {
			return (
			<div>
				<form>
				//Parameter is initalized and set to an empty string.
					<input type = "text"  
                                               placeholder="Enter parameter" 
                                               value = { this.props.parameter } 
                                               onChange = { this.props.OnAddButton } />
					//Add button gets Highlighted when input parameter is valid
					<Button class="Button color changes" onClick={this.onAddButton}
                                                disabled={this.state.disabled}> 
				            Add
					</Button>
				</form>
			</div>
			);
		}
	}
	export default InputField;


../controls/Grid/Grid.js

	//  import required dependancies
	import React, { Component } from 'react';
	// import ReactDataGrid from material-ui- react
	import ReactDataGrid from "react-data-grid";

	// create class based component
	class Grid extends React.Component {

		
		const columns = [
		{
			key: "parameter",
			name: "Parameter"
		},
		{
			key: "actions",
			name: "Actions"
		},
		
		const gridvalue = 0;
		
		//Display message if the grid is empty
		const EmptyGridView = () => {
		const message = "No Parameter to Display";
		};
		
		// render the table to the DOM
		render() {

			const parameters = this.props.parameters;
			return (
			//Evaluation parameter grid with headers
			  <div>
				ReactDataGrid
					//columns that contains Header
					columns={columns}
					gridCount={gridvalue}
					//If the grid is empty
					emptyGridView={EmptyGridView}
				/>
			  </div>
			);
        }
    }
	export default Grid;


