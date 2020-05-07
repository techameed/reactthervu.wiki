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
 * props contains id, type, value, onChange, onSubmit, checked, onCheckbox and placeholder
 * sample props
 * const input = [

		{
			id: 'parameter name'
                        type: 'text',
			value: 'System Environment',
			placeholder: 'Enter a parameter',
                        onChange: function
                        onSubmit: function
		},
	
            	{
			type: 'radio',
			value: '0' or '1',
                        checked: function,
                        onChange: function,
                        onSubmit: function
		},
	
         	{
			type: 'checkbox',
                        onCheckbox: function,
                        onChange: function,
                        onSubmit: function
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
           onSubmit={function}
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
		
		onSubmit={props.onSubmit}  // submit the parameter
	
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
![](http://www.plantuml.com/plantuml/png/VSx1JiCm30RW-vx23m3YFf5fOWVW32-GPUuQaTXHwg2YAEzEcb1KEEpa_gxrvJzEegCaxy1IIFAEippnl6i1xWz_jiz86AqviGzCI09xyFe39qWJ0WzmxV_1_1uC7Bi0KebpXMzwwtiLpltmAs2vov_QfMK6fms-iBjWh8dfD6gwOljyIsTlfVmhlWUSjGyEuV6rrwWWgBoC0erLFpgidCf38YEMgS3gRdUjnDXAgBm9vU6mEo9TadVV)