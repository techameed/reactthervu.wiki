**Problem Statement**
To create button as a generic component

**Jobs to be Done**
1. Create a functional ButtonComponent
1. It receives props from parent component

**Heading**

**Generic ButtonComponent**
* @param - props
* props contain name, isPrimary(attribute to describe whether it is primary or secondary button), onClick function

      const Button = [

         {
             name:Eg.Add 
             isPrimary:true;
             onClick:function
         };
      ]

**Sample Usage**

    <button 
         isPrimary=true;
         onClick={function}/> name='Add'</button>

**Implementation**

import React from 'react';
import PropTypes from 'prop-types';

const ButtonComponent = (props) => {

      return(
             <div>
              <button 
                   type={props.type}                                          //type of the button
                   variant={props.variant}                                        //color represents primary or sec button
                   onClick={props.onClick}> value={props.value} <button>      //name of the button eg.Add, Delete 
             </div> 
      );
}

//prototypes for ButtonComponent

Input.propTypes = {
	
        onSumbit: React.PropTypes.func,
	value: React.PropTypes.string,
};

export default ButtonComponent;

