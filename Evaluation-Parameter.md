## Problem Statement:

	To add, remove and edit a parameter in Evaluation Parameter by the User

## Jobs to be done :

   * create a container [EvaluationParameter.js] that used to manage the **state**and **handle events**
   * create a child components [Form.js] and [Grid.js]
   * Form component receives **props** from container 
   * The values from **props** are set in Input Tag
   * Grid component receives **props** from container 
   * The values are set in the grid component

## Possibilities:
Event : OnAdd()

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
				
Event : OnRemove()

Possibilities:

	1. Selected button is remove.

		possibilities:
			1.1. Only one parameter in the grid
	
			1.2. More than one parameter in the grid

Event : OnEdit() 

Possibilities:
	1. selected button is edit.

		Possibilities:
		1.1. parameter is provided
			1.1.1 Parameter contains uppercase/lowercase
			
			1.1.2 Parameter contains alphanumeric value

		1.2. Parameter is not provided

## Implementation Plan:
### create a container that used to manage the state and handle events
/EvaluationParameter.js

	// import the required dependencies for this component
	import React, { Component } from 'react';

	// create a class based component
	import Grid from '../controls/Grid/Grid.js';
	import Input from '../controls/Form/Form.js';
	import classes from 'EvaluationParameter.module.css';

	// create a class based component
	class EvaluationParameter extends Component {
          constructor() {
          super();

        // manage the state
          this.state = {
   	    parameter: '', //it receives the parameter
            disableAdd: true, //Enable or disable button accordingly
	    existingParameter: [] ,  // array,that have existing parameters
	    errors:{} // If error occurs, it will store error details
	  };
	}
	
	const patternValidation = () => {

		const  patternValidator = "[a-zA-Z]+"; // Pattern to validate alphanumeric, uppercase/lowercase
		// If entered parameter matches with patternValidator
		if (patternValidator accepts parameter) {
		// parameter is valid
		} else {
		// show message "Given parameter is invalid" 
		}
	}
	
	// a click  on the input field and starts typing, will call this eventHandler
	onchangeHandler = (event) => {
		
		//the current text in the input field is changed in state using setstate 
		this.setState({ parameter: event.target.value })
		
	}
    
	//after a add button is clicked, will call this eventHandler
	onAddHandler = (event) => {
		
        // validate parameter
		//Disable the add button
		this.setState({ disabled: false });

		//will get the parameter from user
		//store the entered parameter to a variable
		 let data = [this.state.existingParameter];

		// Push the stored parameter to the table
		existingParameter.push({ parameter: this.state.parameter });
    }
	
	componentDidMount() {
		// when component mounted, start a GET request
		// to specified URL
		axios.get(URL) // use axious to fetch data from db
		// when we get a response map the body to json
		.then(response => response.data)
			// and update the state existingParameter
		.then(data => this.setState({ data }));
    }
	
	const columns  = ['Parameter', 'Actions']
	
	render() {
		return (
			<div>
				<Form OnSubmit = { this.onAdd }
				<Input
					inputType={"text"}
					value={this.state.parameter}
					placeholder={"Enter Parameter...."}
					onChange={this.handleInputChange}
				/>
				// import button component from control folder
				<Button>Add</AddButton> 
				// import Grid Component from control folder
				<Grid columns={columns} data={this.state.existingParameter} /> 
			</div>
		);
	}
}
export default EvaluationParameter;


../controls/InputField/InputField.js

// Generic component
//import the required dependancies
import React from "react";
import PropTypes from 'prop-types';

//create a function component
const Input = (props) => {
  
  return (
		<div>
		<input
			type={props.inputType} //type of the parameter
			value={props.value}  // content of the parameter
			onChange={props.handleChange}  // update the parameter
			placeholder={props.placeholder} /> 
		</div>
    );
};
   //Prototypes for the inputs
	Input.propTypes = {
		inputType: React.PropTypes.string,
		onchange: React.PropTypes.func,
		value: React.PropTypes.string,
		placeholder: React.PropTypes.string,
	};
export default Input;




