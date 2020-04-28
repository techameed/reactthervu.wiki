# Heading
* Form Component
* @param - props
* props contain field, value, onChange, buttonType, action, onSubmit , onDelete
* sample props
    1. const field = [{
                      "name": "empId",
                      "labelValue": "Employee Id",
                      "type": "text",
                      "min" : "3",
                      "max" : "4"
                     },
                     {
                      "name": "empName",
                      "labelValue": "Employee Name",
                      "type": "text",
                      "min": "4",
                      "max": "5",
                     }
                    ]
    2. const value = ["10677", "Sai Ramya"]
    3. const buttonType = "hidden" / "submit"; 
    4. const action = "Add" / "Edit"
    5. const onDelete = onDelete();

* sample usage < Form field={field} 
                      value={value} 
                      onDelete={onDelete}
                      buttonType={buttonType}
                      action={action} />  
* **onDelete** is used on basis of user requirement 
# Problem Statement:
     To create a form component
# Jobs to be Done:
     * Get props from parent component
     * Destructure props 
     * Set the values to Input Tag accordingly
# Implementation Plan:
### Get props from parent component
1. Create form.container.js
2. Create form component with **fields**, **error**, **disabled**
3. Create 
### Destructure props
1. Destructure **props** into **field**, **onChange**, **value**, **buttonType**, **action**, **onSubmit**, ****onDelete****
### Set the values to Input Tag accordingly
1. Map each set of properties from **field** using **map()**
2. **value** prop is based on **field's** index
3. Also set **onChange** , **buttonType**, **action**, **onSubmit**, ****onDelete****
# Sequence Diagram:
![Form](http://www.plantuml.com/plantuml/png/xP91Jm8n48Nl-oicND04uzq8GK4JJXuWthlR9pHsfvjs2Z64_sxBka3KH2vwyjBCPAPllfcySH3b9TQsU3ROBBmo3D3LY1wTh-c6dhYofdgbEwsxudqKSKn5xZZfd2A8ZvL43sgyQm8P5aSl1bOFQArin80SJrQAboagzogBjoR5gXBZE5VdiQoDv6WA2y5Xo8oRA6dAh6wSbuzqubB6O2aAPONc498LsbdXCr-kwYEZFeLivHHhigg4fHWCBwbMpSNb5u80eTisaKHFG-g5FNMl7JpSjkliyhBvTiDjjzVkUdIEd4V0GQrVAQvW-sTztHwlkkl-QrW8-aUQxhQ9XZR6MYf1AwCrc4eLe5FdNgy0w-87Mpne8x_cY_QE_nRu6mjav3M-iS0uFR6sxm00)