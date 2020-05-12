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
 * props contains id, type, value, onChange, checked, onCheckbox and placeholder
 * sample props
 * const input = [

		{
			type: 'text',
			value: 'System Environment',
			placeholder: 'Enter a parameter',
                        onChange: function 
		},
	
            	{
			type: 'radio',
			value: '0' or '1',
                        checked: function,
                        onChange: function
                },
	
         	{
			type: 'checkbox',
                        onCheckbox: function,
                        onChange: function
                }
	]
 * sample usage:

        <Input
           id={id}
    	   type ={type} 
           value={value}
           checked={function}
           onCheckbox={function}
	   onChange={function}
           placeholder={placeholder}/>


## Implementation Plan:

###   //import the required dependencies
     
     import React from "react";
     import PropTypes from 'prop-types';

  ### //create a function component

  const Input = (props) => {

  return (
	
       
         <div>

	    <input
                
                id={props.id} //name of the parameter
 
		type={props.inputType} //type of the parameter
					
                value={props.value}  // content of the parameter
		
                checked={props.checked}// used for type radio
                
                onCheckbox={props.onCheckbox}// used for type checkbox
           			
                onChange={props.onChange}  // update the parameter
	
                placeholder={props.placeholder} /> 
 
         </div>
    );
};
   
   ### //Prototypes for the inputs
	
      Input.propTypes = {
		inputType: React.PropTypes.string,
                onCheckbox: React.PropTypes.func,
                checked: React.PropTypes.func,
		onChange: React.PropTypes.func,
                onSumbit: React.PropTypes.func,
		value: React.PropTypes.string,
		placeholder: React.PropTypes.string,
	};

export default Input;

### Sequence diagram
![Input](http://www.plantuml.com/plantuml/png/RLF1Rjim3BtxAtZhPSi7PF1GeEjXbo5OYrssYshHjZ2952WwQ33qtoT6JLrlEII2-FYUoFVWsw9ET4aH0kL5kuCJ9BtZb9cG53v-Xgy6m1uAaeU1QGpJ8au3Km6TXPTfXYoSIqUi21571HulD6CKRUhGmyzV17_g3_IKSGytYizwyy4AmUzlo2LijwEBY-4FfwAOu9wEGPWIaZOyHpVWpD6ZrAvxKXHma9rK1KLfJKntiwEfwemB3JRnMnc7tq_y_0ymM1dzMWLuwVeUlc1HMGPT1A7lkxRPwim6rnb1SC1mHDziCOM2sbOgK6__ApnKt9W3Ys39J3xGT644UkrxT5Fdee8f7eILpKJuuMBmBO-hqptMflDc9ccFDDctALji4gRvVMxjtDa69b2bt-Tsk9HtHQNgRkrRqIVckEPvdRUcjA8MW66RcA-HNpwT7SbSWjPbuFlPlOBDXjM5Di2QJ2XM2Twi_8QJsv0tDcw_29EgccVkg-OedBQHNtTqdTzUPugdYsEMiCSZHix9daZigomBP9Hw94U3ZUuAKzbrIBwxhNzBYdy1)