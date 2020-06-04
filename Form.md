# Heading
* Form Component
* @param - props
* props contain field
* sample props
    1. const field = {

         //Example Configuration for input type text box

         name: {

             config: {

                       labelValue: "User Name",

                       placeholder: "Enter User Name",

                       type: "text",

                       key: "employeName",

                       bindingKey: "name",

                       value : "Sai Ramya",

                       component : "input",
                       
                       onChange : { name : () => {method you want to invoke for name on change}}

                       isDefaultValidation : true
                          
             },
            
             validation: {
     
                           config: {
       
                                      required: true,
                
                                      isCustomValidationNeeded: true,
        
                                      customValidationCallBack: {
                                                   address: (e) => {
                                             //custom validation methods
                                                   }
                                      }
           
                                      isEmail: false,
       
                                      onlyLetter: true,
                      
                                      min: 5,
                       
                                      max: 12
            },
      
             message: {
                          required: "User Name should not be empty",
        
                          min: "User Name must contain minimum of 5 character",
        
                          max: "User Name should be within 12 character"
             }
     },

     //Example Configurations for button

     update : {

        config : {

          bindingKey: "update",

          component: "button",

          name : "Update",

          key: "update",

          className: //give css class name,

          isDefaultValidation : false,

          isPrimary: false,

          onClick : {

            update :  (e) => {//method that should be invoked when update button is clicked}

          },

          disabled: false 

        }

  }
 
 2. sample usage < Form field={field} />  
# Problem Statement:
    To create a form component
# Event - 1
    On-load
# Jobs to be Done:
    * Destructure props
    * Create Form
# Implementation Plan - 1
## Destructure props
1. In **render()** method destructure props as **field** 
## Create Form
1. In **render()**, define a constant **form** as empty array
2  Pass **form** to **return()**
2. Create a loop for which field values will be set into html elements

     * For each element  **formField** in **field**, invoke **onFieldRender()** and pass field[formField] as argument

     * **onFieldRender()** will return a component,which will be pushed into **form** 
3. In **onFieldRender(currentFieldConfiguration)**
     * Declare a array variable **field**
     * Get **component** configuration from **currentFieldConfiguration**
     * Import Input, DropDown, Button component files
     * If **component** is **input**, then set configurations to label and input then push to **field**
         * Example : <label>{currentFieldConfiguration.config.labelValue}</label>

         * Example : <Input  id={currentFieldConfiguration.config.bindingKey}

                             type={currentFieldConfiguration.config.type} 

                             placeholder={currentFieldConfiguration.config.placeholder}

                             onChange={validateForm}

                             value={value[currentFieldConfiguration.config.bindingKey]} />

         * Example : <span>{error[currentFieldConfiguration.config.bindingKey]}</span>
         * <span> element will display error message for each input's value
         * Maintained **error** in state for each input 
     * If **component** is **button**, then set configurations to button component then push to **field**
         * Example : <Button name = {currentFieldConfiguration.config.name}

                             disabled = {currentFieldConfiguration.config.disabled}
 
                             className={currentFieldConfiguration.config.className}

                             isPrimary={currentFieldConfiguration.config.isPrimary}

                             onClickFunction= 
                                   {currentFieldConfiguration.config.onClick[currentFieldConfiguration.config.bindingKey]}
  
                      />
      * If **component** is **drop down**, then set configurations to drop down component then push to **field**
          * Example : <DropDown option={currentFieldConfiguration.config.options}

                                value={currentFieldConfiguration.config.value}

                                onChange = {validateForm}

                                id={currentFieldConfiguration.config.bindingKey}

                                isAllOptionNeeded={currentFieldConfiguration.config.isAllOptionNeeded}

                        />
 
   * Return **field** array
# Sequence Diagram:
### onload Form
[![onloadForm](https://user-images.githubusercontent.com/63391496/82906272-9bff8300-9f82-11ea-82f0-e91e7eb7ff6a.png)]

# Event - 2
    On Change
# Jobs to be Done:
    * Get value
    * Validate Value
    * Set value
# Implementation Plan - 1
1. In **onValidateValues(currentValue, currentField)**,
     * Store **field** from **props** in a constant variable **fields**
     * And also declare **error** as empty object and **isCurrentValueValid** variable as true
     * Using **currentValue** length, check following validations for **required**, **min**, **max** from 
       **fields[currentField]** only **isDefaultValidation** is true
     * And if **isEmail** is true, then check given value matches the pattern
     * And if **isCustomValidation** is true, then check whether custom validation is available for **currentField** 
     * If available invoke call back for respective **currentField** through props 
     * If **currentValue** does not matches with validation, then change **isCurrentValueValid** as false
     * And display error message for respective **currentField** in **fields**
     * Invoke onChange of respective field and pass current event, isCurrentValueValid as arguments
   
# Sequence Diagram:
### onChange Form
[![onChangeField](https://user-images.githubusercontent.com/63391496/82908518-b5ee9500-9f85-11ea-9310-7b9f972a11d9.png)]