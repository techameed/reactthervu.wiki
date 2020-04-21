**Problem Statement**
To create ButtonComponent as generic component

**Jobs to be Done**
1. Create a functional ButtonComponent
1. It receives props from parent component

**Heading**

**Generic ButtonComponent**

const Button = [

         {
           name:"text"
           onClick:function
        };
]

**Sample Usage**

    <Button name="text" onClick={function}>

**Implementation**

import React from 'react';

const ButtonComponent = (props) => {

      return(
             <div>
              <Button {props.name} onClick={props.onClick}/>
             </div> 
      );
}

export default ButtonComponent;

