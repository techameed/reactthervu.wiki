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

                       defaultValidation : true
                          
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

          defaultValidation: false,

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
1. Define a constant **form** as empty array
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
# Event - 2
    On Change
# Jobs to be Done:
    * Get value
    * Validate Value
    * Set value
# Implementation Plan - 1
1. In **onFieldValueChange()**,
     * Get current event
     * Invoke **onValidateValues()** and pass current event **value**, **id** as arguments
     * Based on **onValidateValues()**, if it returns true invoke call back to set value in state
     * And then pass current event to it
2. In **onValidateValues(currentValue, currentField)**,
     * Store **field** from **props** in a constant variable **fields**
     * And also declare **error** as empty object and **isCurrentValueValid** variable as true
     * Using **currentValue** length, check following validations for **required**, **min**, **max** from 
       **fields[currentField]**
     * And if **isEmail** is true, then check given value matches the pattern
     * And if **isCustomValidation** is true, then check whether custom validation is available for **currentField** 
     * If available invoke call back for respective **currentField** through props
     * If **currentValue** does not matches with validation, then change **isCurrentValueValid** as false
     * And display error message for respective **currentField** in **fields**
    
# Sequence Diagram:
![onload Form](http://www.plantuml.com/plantuml/png/RLDDRnCn5BptLuno2KX55KYzh4XLaHQ4a2gaYfvwSTOlMLD_BFPRseZcl_DiRvUmS5Z7pszcF7R6m6LY5Nbm5i7ReFJ74Dt92Q0i0xb09Ayfoj9N9LDU1zS7BnEykQY01hS2mJhuhTaDKR497jp5CEmwz37qISZFpyyo-i24Q7OT8spdWWtQu1DZQyXghF3htiChHqsPeItwjR1gG_PEsK6QYs-98cu4k3YLLczLIrsmubbwrvwb-JU2ztscCJrngHzeBoMvteOzJQYDyThutPVIz7aLz_wGEp-LDRgSyZ_E8lqOJ2JTWED06MxIUaWStDr4ko7I4m82QMU0jRBsWseVH3AtbTQHKchmYbvZTL4NpyugwyWE774NTCf6osVIjLF6DjWgcugPuEtU4ZF5viKVdF4DplFKgQS6Rz_9x51AsLJjQ7Qmemj7wi9WDJQ4HyETyK96swceMgPOhf6gWKKnWjkCpod8578zxmkeE5ZC56KnX-GSrMzQJ0uhSeGMDNfgYRJilX0CS90n3uSfUAiLhYZ9aLiU8abvCgPx3763n8f9zBsSk4OmGNaDYZ54XCrtQdb6GeDFn3NY1QkFjXXNKzKg5cPFf9XGbd6rzygPjcWURL52ZcPY4PP_Shy4Xn6nZS6DZe_Odtq_yClRN1wzYkKfbla9v5-ZyoY1wvJVLSt2csdE3drThiJuySuUZRLmodYMRxolCJhOofnKsrKjuLJzVpMlJ1AFUoYyJxto5o1BZZoNOCr5nLpTMtJ8w-bVlfHYSFOt)

![onChange Field ](http://www.plantuml.com/plantuml/png/XPHBRnCn4CVl-oa6SMWYbS852Q6cgXfQL24U4j1JBnDxahNgnsAFyv3wuV4ZpOPa8tge77lc__zvPjRNWT5pD1gSdRPe5tIdICkc-Ht8mvihk7FUm4UujKo-_FX4Z4e7K1RkRHUvn5yq9QwFlsTOAQrJrD8zKH8lOG-e8rMRqRXvVdvkKFFW8JIJoGu99fEcUEqPV2Q6UKu39G6jX6LEFyGGBOadu9RoiPB8obcOEm-4eWLHrMURYgdiuYMCUgBHJ5cPZhxGvhnuXF7EvGTwiZnrfdCsBPBX3GQIa4mySVIsKi7SEpCaFNwqC8q-Ym0joMwBDYFeC6GXTbiF43iJTblmAbuw4JW90xVUnKKBdNTTkCWInIRySZ_p-QXOZC4GjqusP6LfGIhqGr-SLEhQa-qULObHlVH10sAN8-fbIXDErhj3pqf4ZNxRjQE1cOEdFr5vag02i8zqNjLMBIL13uhp0PcEDv0KhUD7czFgZbIXqxW1yZuT6We15mGO7ksbS3fjlVvmyoxzNPsLoVw6XY2qBcgPbM16LUViycq9lne2T5PlD36Jto7sDzxd5CuoAXjA1jIK14iwq33eCUNtFZC0UWBKsgr8dWAi3J7AbZuONFyx3L1hLSUHreAe1Ere3kpXxB10svolk5OccgtGgvvcNry5c56YBJWd7FODKdG9TNDu_tBdNdgW4IhS6bHwg0iTvdGB1bcqi5BSma8joLQqq7TXcEhUbi45olf730SGqnZOcVxZEJ6ueeJzzukWjGhSJxQQrvsqH12ezGoJPiuKzSMeQRiNexwqyeYqFaILAuicfJsKEbiXhKEIAuy2DDVfVpJwBm00)