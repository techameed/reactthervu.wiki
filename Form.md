# Heading
* Form Component
* @param - props
* props contain field, value, onValidatedValuesCallback
* sample props
    1. const field = {

         name: {

             config: {

                       labelValue: "User Name",

                       placeholder: "Enter User Name",

                       type: "text",

                       key: "employeName",

                       bindingKey: "name"
              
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
     }
  }
 2. const value = {id: "10677", name: "Sai Ramya", year:"2019", batch: "B1" }
 3. const onChange = this.updateState()
 4. sample usage < Form field={field} 
                        value={value}
                        onChange={onChange}
                 />  
# Problem Statement:
    To create a form component
# Event - 1
    On-load
# Jobs to be Done:
    * Destructure props
    * Create Form
# Implementation Plan - 1
## Destructure props
1. In **render()** method destructure props as **field** and **value**
## Create Form
1. Define a constant form as empty array
2. Create a loop for which field values will be set into html elements
     * For each element  **formField** in **field**, set values to label , input , span element 
         * Example : <label>{field[formField].config.labelValue}</label>
         * Example : <input> id={field[formField].config.bindingKey}
                             type={field[formField].config.type} 
                             placeholder={field[formField].config.placeholder}
                             onChange={onFieldValueChange}
                             value={value[field[formField].config.bindingKey]} />
        * Example : <span>{error[field[formField].config.bindingKey]}</span>
     * <span> element will display error message for each input's value
     * Maintained **error** in state for each input 
3. For each change in value, invoke **onFieldValueChange()**
4. And push elements into **form** using **push()**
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