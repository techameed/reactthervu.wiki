**Problem Statement**
To create ButtonComponent as generic component

**Jobs to be Done**
1. Create a functional ButtonComponent
1. It receives props from parent component

**Heading**

**Generic ButtonComponent**
* @param - props
* props contain ButtonName and onClick function

const Button = [

         {
             type:Button  
             onClick:function
             variant:'primary'
             value:'Eg.Add'
         };
    
         {
             type:Button
             onClick:function
             variant:'secondary'
             value:'Eg.Add'
         };

         {
             type:Submit
             onClick:function
             variant:'primary'
             value:'Eg.Add'
         };

         {
             type:Submit
             onClick:function
             variant:'secondary'
             value:'Eg.Add'
         };

          {
             type:Reset
             onClick:function
             variant:'primary'
             value:'Eg.Add'
          };

          {
             type:Reset
             onClick:function
             variant:'secondary'
             value:'Eg.Add'
          };

]

**Sample Usage**

    <Button 
         type={type} 
         value={value}
         variant={primary}
         onClick={function}/>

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

