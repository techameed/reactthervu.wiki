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
                   {props.isPrimary}
                   {props.onClick}>
                   {props.name}
               </button>      
             </div> 
      );
}

//prototypes for ButtonComponent

Input.propTypes = {
	
        onSumbit: React.PropTypes.func,
	value: React.PropTypes.string,
};

export default ButtonComponent;

