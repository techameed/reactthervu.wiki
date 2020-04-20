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
	import Input from '../controls/Input/Input.js';
	import classes from 'EvaluationParameter.module.css';

        //set state in initial value
        const initialState = {
          parameter=''
        }
        // create a class based component
	class EvaluationParameter extends Component {
          constructor() {
          super();

        // manage the state
          this.state = {
   	    parameter: '', //it receives the parameter
	    existingParameter: [] ,  // array,that have existing parameters
	    errors:{} // If error occurs, it will store error details
	  };
	}
	 
       //when input field is given,it gets validated which is invoked in add eventHandler
      onValidateParameter = () => {

		const  patternValidator = "[a-zA-Z]+"; // Pattern to validate alphanumeric, uppercase/lowercase
		// If entered parameter matches with patternValidator
		if (patternValidator accepts parameter) {
		// parameter is valid
          	} else {
                //parameter is invalid
                //pop up message "Parameter can't be alphanumeric"
                }
       
	}
	
	// a click  on the input field and starts typing, will call this eventHandler
	onChange = (event) => {
		
	   //the current text in the input field is changed in state using setstate 
	   this.setState({ parameter: event.target.value })
	  
	}
    
	//after a add button is clicked, will call this eventHandler
	onAdd = (event) => {

           // validate parameter
           const isValid = this.onValidateParameter // invoked the validation function
             if (isValid) { //conditions get satisfied
               //will get the parameter 
	       //store the entered parameter to a variable
	          let data = [this.state.existingParameter];
	       // Push the stored parameter to the grid
               //clear the textbox,
               this.setState(initialState);
         }
	
	componentDidMount() {
		// when component mounted, start a GET request to specified URL
		// use axious to fetch data from db
		// when we get a response map the body to json
		// and update the state with data
        }
	const columns  = ['Parameter', 'Actions']
	render() {
		return (
			<div>
			  <Form onSubmit={ this.onAdd }
			  <Input
			     inputType={"text"}
			     value={this.state.parameter}
			     placeholder={"Enter Parameter...."}
			     onChange={this.onChange} />
			   // import button component from control folder
                           // Get props and disable the add button 
			     <Button disable={!this.state.paramter} >Add</Button> 
			   // import Grid Component from control folder
			     <Grid columns={columns} data={this.state.existingParameter} /> 
			 </div>
		 );
	}

}  export default EvaluationParameter;


## Problem Statement :
 
	To create a input textbox as generic component 

## Jobs to be Done:

    * Create a functional component 
    * It receives props from parent component
    * The values are set in the Input tag
    * Prototypes are set to the input for checking the type

## Implementation Plan: 

### Generic input component

 * @param - props
 * props contains type,value,eventhandler and placeholder
 * sample props

 * const input = [

		{
			type: 'text',
			value: 'System Environment',
			placeholder: 'Enter a parameter',
                        onChange: function
		},
	
            	{
			type: 'text',
			value: 'Thought Process',
			placeholder: 'Enter a parameter',
                        onChange: function
		},
	
         	{
			type: 'text',
			value: 'Caliber',
			placeholder: 'Enter a parameter',
                        onChange: function
		}
	]
 * sample usage:

        <Input
    	   type ={type} 
           value={value}
	   onChange={function}
           placeholder={placeholder}/>


###   //import the required dependencies
     
     import React from "react";
     import PropTypes from 'prop-types';

  ### //create a function component

  const Input = (props) => {

  return (
	
      <form onSubmit={props.onSubmit}>
       
         <div>

	    <input

		type={props.inputType} //type of the parameter
					
                value={props.value}  // content of the parameter
					
                onChange={props.onChange}  // update the parameter
					
                placeholder={props.placeholder} /> 
 
         </div>
    );
};
   
   ### //Prototypes for the inputs
	
      Input.propTypes = {
		inputType: React.PropTypes.string,
		onchange: React.PropTypes.func,
		value: React.PropTypes.string,
		placeholder: React.PropTypes.string,
	};

export default Input;




