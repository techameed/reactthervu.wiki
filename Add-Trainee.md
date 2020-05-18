## Event : OnLoad (Add trainee page)
## Jobs to be done : 
     - create a component and destructure the props.
     - create a div wrapper for add trainee page.
     - create a div for add trainee text content.
     - create a labels and import input box. 
     - create a div wrapper for buttons.
     - create a div for cancel and add trainee button. 
## Implementation Plan :
###  Files creation 
       - create a AddTrainee.container in trainee folder.
       - create a addTrainee.css in trainer folder.
###  component creation
       - create a component name it as AddTrainee which returns jsx.
       - destructure the props{onChangeEmployeeName,
         onChangeEmployeeBatch,onChangeEmployeeYear}.
       - export default AddTrainee container.

###  Create a wrapper for add trainee page 
       - inside a return scope of render method create a div element wrapper for add 
         Trainee page give a class name as add-trainee.
         
###  create a div for add trainee content 
       - create a div element to display the add trainee text content with css class name 
         of add-trainee-content.  

### create a labels and input box 
      - create a div wrapper for display the labels and input box with css class name 
        trainee-form.

      - labels and input boxes should be placed to next to each other.

      - create a div and give a class name as employee-id-row, create a div width 40% of
        employee-id-row for label employee id give a class name as employee-id-label then 
        create a div width 60% of employee-id-row for input box give a class name as 
        employee-id-input-box then use <Input> with some props value. 

      - create a div and give a class name as employee-name-row, create a div width 40% of
        employee-name-row for label employee name give a class name as employee-name-label then 
        create a div width 60% of employee-name-row for input box give a class name as 
        employee-name-input-box then use <Input> with some props value. 

      - create a div and give a class name as employee-batch-row, create a div width 40% of
        employee-batch-row for label batch  give a class name as employee-batch-label then 
        create a div width 60% of employee-batch-row for input box give a class name as 
        employee-batch-input-box then use <Input> with some props value. 

      - create a div and give a class name as employee-year-row, create a div width 40% of
        employee-year-row for label Year give a class name as employee-year-label then 
        create a div width 60% of employee-year-row for input box give a class name as 
        employee-year-input-box then use <Input> with some props value.  
> Example : <Input type="number" placeholder="Enter the year" value={this.state.employeeYear} onChange={onChangeEmployeeYear } />       


### create a wrapper for buttons 
      - create a wrapper for display the cancel button and add trainee button and give css
        class name as buttons.
### create a div for cancel and add trainee button 
      - create a div for cancel button give css class name as cancel-button then use
        secondary button from control folder make it as left of buttons wrapper.
      - create a div for add trainee button give a css class name as add-trainee-button which is 
        disabled give conditionally css class name when if employeeid,name,batch,year is not null
        give enabled css class name using template literal,then use primary button from
        control folder make it as right of buttons wrapper. 
### Sequence diagram:
![AddTraineeOnLoad](https://user-images.githubusercontent.com/63367358/82192335-7a165880-9911-11ea-83e9-d7d3926eaf45.png)

## Event : OnChange (Add trainee page)
## Jobs to be done : 
     - create a onChange methods for  name, batch, year 
       should be create in parent(trainee page).
## Possibilities :
     - Fields with correct filled values (Add Trainee button enabled).
     - Fields with null values (Add Trainee button disabled).
     - Fields with with non allowed characters and special characters.
## Implementation Plan :

      - create a function name it as onChangeEmployeeName which accepts event as parameter
        get the event target value and set to property employeeName in state using set state,
        give this method to props of input for onChange.

      - create a function name it as onChangeEmployeeBatch which accepts event as parameter
        get the event target value and set to property employeeBatch in state using set state.
        give this method to props of input for onChange.

      - create a function name it as onChangeEmployeeYear which accepts event as parameter
        get the event target value and set to property employeeYear in state using set state.
        give this method to props of input for onChange.
### Sequence diagram:
![AddTraineeOnChange](https://user-images.githubusercontent.com/63367358/82194758-f199b700-9914-11ea-9a5e-3fe8c67f37fe.png)

## Event : OnClear (Add trainee page)

## Jobs to be done : 
     - create a onClick event function for cancel.

## Implementation Plan :

### create a onClick event function for cancel
      - create a function name it as onClearEmployee.
      - create a one object
          event = { 
            target : {
            value:''
          }
      - Invoke the onChangeEmployeeId, onChangeEmployeeName , 
        onChangeEmployeeBatch, onChangeEmployeeYear with event object
      - set the empty values for employeeId, employeeName, employeeBatch, employeeYear in state 
        using set state method.
      - give this method for onClick attribute of cancel button.
### Sequence Diagram:
![AddTraineeOnClear](https://user-images.githubusercontent.com/63367358/82195806-746f4180-9916-11ea-8394-65af9f908d41.png)


## Event : OnAdd (Add trainee page)

## Jobs to be done : 
     - create a validate function for employee.
     - create onClick event methods for add trainee button.

## Implementation Plan :
### create a validate function            
      - create a function name it as validateEmployeeNameBatch which accepts employee object as parameter.
      - check employee.name allow only alphabets using regex [A-Z a-z] if not match with this
        pattern display a error message. 
      - check employee.batch allow only alphabets and numbers using regex [A-Z a-z 0-9] if not
        match with this pattern display a error message. 

### create a onClick event function for add trainee 
      - create a function name it as onAddEmployee.
      - invoke validateEmployeeNameBatch function.
      - prepare a object name it as employee with id,name,batch,year properties
      - assign the values with respective state properties.
      - import axios instance from app.axios.js using that instance create post request
      - pass url(backend) and employee object to post method. 
      - use promise .then and .catch method for getting response or error.
      - check the response if positive display the created message,
      - finally invoke OnclearEmployee for clear the boxes.  





