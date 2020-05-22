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
 * props contains id, type, value, disabled, onChange, checked, onCheckbox and placeholder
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
           disabled={disabled}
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
                
                disabled={props.diabled}  // used for disable the input
		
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
                 checked: React.PropTypes.boolean,
                 disabled: React.PropTypes.boolean,
		 onChange: React.PropTypes.func,
                 value: React.PropTypes.string,
		 placeholder: React.PropTypes.string,
	};

export default Input;

### Sequence diagram
![Input](http://www.plantuml.com/plantuml/png/RLF1ZjD03BtdAtph1Ve1HKKhBNlWWYfsnGKkquoJZ9ZO8uzJRONstnbtjaq3ELHH_FoUxVVIXwnET1eZ14gJDWSdIFh8Os92KlZu6RuQ03l8I1vQfYxqapWDJ1bq49xw0P9moWsn8aJi5BYxqGeZQrM7FVpyHV2d_43F2NUmKNpLpGSh1B_Ra1knlfrSd0n_FcV54Pxe58HfHAhTFcHtZEXBH-TYBYGmLegknO6ZHod84oaAE4XEYgwYL6ccny5HNzIxYLgxurR6zlUHN_y1MYkZdwi0Ryr-3rymgqojJeAmtpVrtjcl1Qu3Wc2BuOI-ccKA6RKUcg6y_Q_mZ7fXjYo2EJ7vGFsL4UYzxyNrZOiAfdWGLZPhuOUBmTUKLhTxAKsNoqpIXbJPsvOrJ0dzS9zcVMxj0XCeqlTf7gxbRLOfkalxPlJ87D5LT-Sart6czXRBt74VKDryVVgSzP9hsE9ZMIE_VRhucZW7BPR0zqi66QkPivTrWJdVaAqIl0No3Nkt82_2MFxRJAfeNhZlcftmkFnmrdEPzxVfJF5yzHq2WSSJHawZZHZP5raMI2ZbCJfgRNMNcVAsGVBD0vAVnlWN)