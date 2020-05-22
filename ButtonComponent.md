**Problem Statement**
To create button as a generic component

**Jobs to be Done**
1. Create a functional ButtonComponent
1. It receives props from parent component

**Heading**

**Generic ButtonComponent**
* @param - props
* props contain name, isPrimary(attribute to specify whether it is primary or secondary button), onClick function, 
    className(To give CSS based on requirement)

      const Button = [

         {
             name:'Eg.Add' 
             className:'Eg.AnyClassName'
             isPrimary:{true};
             onClickFunction:{function}
         };
      ]

**Sample Usage**

    <ButtonComponent
         name='Add'
         className='anyClassName'
         isPrimary={true};
         onClickFunction={function}/>

**Implementation**

import React from 'react';

import PropTypes from 'prop-types';

const ButtonComponent = (props) => {

    const{className, isPrimary, onClickFunction, name} = props;

      return(
             <div>
              <button 
                   className={`${className} ${isPrimary ? 'primary': 'secondary'}`}  
                   onClick={props.onClickFunction}>
                   {props.name}
               </button>      
             </div> 
      );
}

    //prototypes for ButtonComponent
    ButtonComponent.propTypes = {
       isPrimary:true
     }
       
    ButtonComponent.propTypes = {
	
          isPrimary: PropTypes.bool,
          name: PropTypes.string.isRequired,
	      onClickFunction: PropTypes.func,
          className: PropTypes.string
    };

    export default ButtonComponent;

