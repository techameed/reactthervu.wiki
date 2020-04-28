# Heading
* Form Component
* @param - props
* props contain field, value, onChange, value, action
* sample props
    1. const field = [{
                      "name": "empId",
                      "labelValue": "Year",
                      "type": "text"
                     },
                     {
                      "name": "empName",
                      "labelValue": "Batch",
                      "type": "text"
                     }
                    ]
    2. const value = ["10677", "Sai Ramya"]
    3. const onChange = onFieldValueChange();
    4. const buttonType = "hidden" / "submit"; 
    5. const action = "Add" / "Edit"
* sample usage < Form field={field} 
                      value={value} 
                      onChange={onChange}
                      onSubmit={onSubmit}
                      onDelete={onDelete}
                      buttonType={buttonType}
                      action={action} />  
* **onDelete** is used in case of update trainee only 
# Problem Statement:
     To create a form component

# Jobs to be Done:
     * Get props from parent component
     * Destructure props 
     * Set the values to Input Tag accordingly
# Implementation Plan:
### Get props from parent component
1. Get props
### Destructure props
1. Destructure **props** into **field**, **onChange**, **value**, **buttonType**, **action**
### Set the values to Input Tag accordingly
1. Map each set of properties from **field** using **map()**
2. **value** prop is based on **field's** index
3. Also set **onChange** , **buttonType**, **action** 
# Sequence Diagram:
![Form](http://www.plantuml.com/plantuml/png/xP1DImGn38Rl_HLXBwkmubtSPVKWUF8YthDDd0cRIOSsLVptrYaYYE37sKlfc-Rf2y--E6QlauO7uUVxZ6BCSBQ3cvGdk80xYohn25T4xu_NrJqPX83gVIsp4UUmt1jwQtFrnfOsXfZiKOQQqQL1FkPKXn7cdERo6UZJ4yK3wmQUK2jl85aSqGO6D6gXrCCaVlf5byEbBC5VPeOjhFhggd-qNIFH-dpt4p1puGykeaNMXlwXarZPkR4WXQJWGJcmKVX6DfCugDZnN_Al93SMUWACRoeMsVjsr4bV0G00)