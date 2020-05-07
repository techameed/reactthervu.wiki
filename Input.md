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
__[http://www.plantuml.com/plantuml/png/RLEnZjim3Dtz5ToojFc052aEkDxGfGYQGvTsKIp65YgH0aK55nJtxvNi6AhJ38aaak-9V4z-Icf4S_3TmGYIFdE8J6K37p_3LufPOGS9oKBFT7P35gEEAO6EmdaO8Gh7r14hWiUp0fyNM4Ka1JUTzl3p5y6VyWEzHjp1Hl5DDnzgmDdTXap0-NGnFjVyyPeK0xpGnGbJGBfLHszw7DbRb5BrGee21gAHmb3sSn7JysXeA3pdJ7tj-1O-vbDmUXykrTZ_Fl7RNQAlORGj2l3UxVVm1PDAxZKBmdxVpGCtmLPv7H44UtGNjBDQbI6XpfCcAAV_6Owe4x9d4KoHoJeQ5eIZMzsh6JhZ5IhZGLYvQWi_Z7TsjkbXTw-bQ9giKkg82-tIvUock65SsJcjspf19IZK_zfvMCBRf59ur_Arx8dPDviVuvfvBLiDABdcu8FSwcKy8dx_DAaLEJajWyBtITc4iqHDeRcvvffBDU9ibVaR3cO5Naby_n7je71Es1ldMJYidyDZjLl_zNOcVrtKhEvRlA3d6EeLWMsXPO68KfPWgA-jcyIKjXsIxPxANmx-Bm00](Input Component)__