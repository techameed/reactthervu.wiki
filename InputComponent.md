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
![Input](http://www.plantuml.com/plantuml/png/RPF1Rjim38RlVWhUSjdo01ao5EXws6K8rcANxQ9Aj2rC8WMA3XeCVVT9LbpFQmw949B_9_AdSfVLY4unWASqQNSoWgJt71CJaiB7p_2r9k006Sc1PUhzC8bHpvH1H-5f6249fzmHAqB0Ne7xHLOLMHiTZl3p5y6VyW6z93p0Jl55TnzgmBl3Zap4zkjimbJpZvUi6E61pbwO8jArEWLZSUJWK4hL0oaA64X62a5HMX7J_MXeA9n-8bixVWkZ_VtCB_ybR0sZMwC0hztn25ymgqnM9q4u7hissUhC9gyZWg15VqRNRAc4ZDf6oWK0xmcFgBFIiWZcnEGy3Ol2qxNkoGoT2GgLU19MhYR23nEyQ_kusTrJAPedgqWTSS4kNRQrYH_6pTxcSrydg822_dTlfoMypog5kxLlpJup1pIBxVRDzhLYiNhT-ctwkikjjkOsZ-6M-FNJx5lYxBMC3DzdZpCsirQlMWFh_dok4U-guTzmC1lnnkpj_wQY2dFMNfczSDm-ZDk-h_tNsvd2PV4LF873CmPEiLuHsHKi2oIKSaH3jhPkCbFUTqYkkojVKmpXBm00)