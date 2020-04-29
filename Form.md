# Heading
* Form Component
* @param - props
* props contain field, button
* sample props
    1. const field = [{
                      "name": "id",
                      "labelValue": "Employee Id",
                      "type": "number",
                      },
                      {
                      "name": "name",
                      "labelValue": "Employee Name",
                      "type": "text",
                      }
                     ]
    2. const button = [
                       {
                        "type": "button",
                        "value": "Delete"
                        }, 
                       {
                        "type": "button",
                        "value": "Cancel"
                        }, 
                        {
                        "type": "submit",
                        "value": "Submit"
                        }, 
                      ]
* sample usage < Form field={field} 
                      button={button}
               />  
# Problem Statement:
     To create a form component
# Jobs to be Done:
     * Get props from parent component
     * Destructure props 
     * Set the values to Input Tag accordingly
# Sequence Diagram:[Form]
