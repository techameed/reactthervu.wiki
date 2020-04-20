## Problem Statement :
 
	To create a input textbox as generic component 

## Jobs to be Done:

    * Create a functional component 
    * It receives props from parent component
    * The values are set in the Input tag
    * Prototypes are set to the input for checking the type

 
## Heading :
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


## Implementation Plan:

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

