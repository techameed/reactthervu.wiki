# Heading
* Form Component
* @param - props
* props contain field
* sample props
    1. const field = {

        //Example Configuration for input type text box

        key: "employeId",

        component: "input",

        labelValue: "User Name",

        id:"name",

        bindingKey: "userName",

        type: "text",

        placeholder: "Enter User Name",

        onChange: () => {--onchange method--},

        disabled: false,

        value: "Sai Ramya",

        defaultValidation: true, 
        
        isCustomValidationNeeded: false,

        customValidation: () => {--any customValidation method--}

        validation: {

          min: 5,

          max: 12,

          required: true,

          isEmail: false,

        },  

        message: {

          min: "User Name must contain minimum of 5 character",

          max: "User Name should be within 12 character",

          required: "User Name should not be empty",

          customValidationErrorMessage : "Address custom validation method"

        },

    },

    {

          key: "delete",

          component: "button",

          name : "Delete",

          disabled: false,

          className: //css class for button component,

          isPrimary: true,

          onClick : () => {-any method for onClick--},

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
1. In **render()**
     * Map each **fieldConfig** in **field** to respective html element using **map()**
     * And Invoke **onFieldRender()** and pass **fieldConfig** as argument to it

2. In **onFieldRender(fieldConfig)**
     * Get **component** from **fieldConfig** 
     * Using **component**, set configuration from **fieldConfig** to respective html element using switch case 
     * And return that html element 
     * Import Input, DropDown, Button component files
     * If **component** is **input**, then set configurations to label and input 
         * Example : <label>{fieldConfigu.labelValue}</label>

         * Example : <Input  id={fieldConfig.bindingKey}

                             type={fieldConfig.type} 

                             placeholder={fieldConfig.placeholder}

                             disabled={fieldConfig.disabled ? "disabled": ""}

                             onChange={(event) => {validateForm(event, fieldConfig)}}

                             value={fieldConfig.value} />

         * Example : <span>{error[fieldConfig.bindingKey]}</span>
         * <span> element will display error message for each input's value
         * Maintained **error** in state for each input 
     * If **component** is **button**, then set configurations to button component 
         * Example : <Button name = {fieldConfig.name}

                             disabled = {fieldConfig.disabled}
 
                             className={fieldConfig.className}

                             isPrimary={fieldConfig.isPrimary}

                             onClickFunction= {fieldConfig.onClick}
  
                      />
      * If **component** is **drop down**, then set configurations to drop down component then push to **field**
          * Example : <DropDown option={fieldConfig.options}

                                value={fieldConfig.value}

                                onChange = {(event) => {validateForm(event, fieldConfig)}}

                                id={fieldConfig.bindingKey}

                                isPlaceholderHidden={fieldConfig.isPlaceholderHidden}

                        />
 
# Sequence Diagram:
### onload Form
[![onload](![onloadForm](https://user-images.githubusercontent.com/63391496/84736160-d62cd500-afc2-11ea-9832-73f9c7b49936.png)]


# Event - 2
    On Change

# Jobs to be Done:
    * Get value
    * Validate Value

# Implementation Plan - 1
1. In **validateValue(event, currentFieldConfig)**,

     * Declare a const variable store state of error in it
     * Declare a const variable store current value in it
     * Check various scenario for default validation
         * If defaultValidation is not true and customValidation is true 
         * And if custom validation method returns false, then set custom validation error message from 
           **currentFieldConfig** to error in state
         * If defaultValidation is not true and customValidation is not true
         * Then, invoke just invoke on change event of current field and pass **event** and **error** object of current 
           event
     * Check if current field is required, if required is true then check length 
     * If length is zero, then set error message from **fieldConfig** to error
     * Then check min and max with data provided in **fieldConfig**
     * If current values does not match with min and max condition then set error message in error
     * Also check value isEmail or not , then if does not matches given pattern then set error to it
     * Also invoke custom validation method for current event, if isCustomValidation is needed
     * And also check whether custom validation return to set error
     * If true,then set error else set error for current event as empty string value 

# Sequence Diagram:
### onChange Form
[![onChange](![onChangeField](https://user-images.githubusercontent.com/63391496/84736028-89e19500-afc2-11ea-9c3a-10f3ad1234b5.png)]



