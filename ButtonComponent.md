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
             color:'primary'
         };
    
         {
             type:Button
             onClick:function
             color:'secondary'
         };

         {
             type:Submit
             onClick:function
             color:'primary'
         };

         {
             type:Submit
             onClick:function
             color:'secondary'
         };

          {
             type:Reset
             onClick:function
             color:'primary'
          };

          {
             type:Reset
             onClick:function
             color:'secondary'
          };

]

**Sample Usage**

    <Button 
         type={type} 
         value={value}
         color={primary}
         onClick={function}/>

**Implementation**

import React from 'react';
import PropTypes from 'prop-types';

const ButtonComponent = (props) => {

      return(
             <div>
              <Button 
                   type={props.type}          //type of the button
                   value={props.value}        //name of the button eg.Add, Delete
                   color={props.color}        //color represents primary or sec button
                   onClick={props.onClick}/>  //onclicking the button
             </div> 
      );
}

//prototypes for ButtonComponent

Input.propTypes = {
	
        onSumbit: React.PropTypes.func,
	value: React.PropTypes.string,
};

export default ButtonComponent;

